<template>
  <div class="content">
    <!-- 本地视频元素 -->
    <video ref="localVideo" id="callerPlay" width="300" height="500"></video>
    <!-- 远程视频元素 -->
    <video ref="remoteVideo" id="remoteVideo" width="100" height="200"></video>
    <!-- 操作按钮区域 -->
    <el-space wrap>
      <el-button type="success" @click="callRemote" :disabled="caller">发起视频</el-button>
      <el-button type="danger" @click="hangUp" :disabled="!caller">挂断视频</el-button>
    </el-space>
  </div>
</template>

<script setup>
import { io } from "socket.io-client";
import { onMounted, ref } from "vue";
import { ElMessageBox } from "element-plus";

// 状态管理
const caller = ref(false); // 是否为呼叫方
const calling = ref(false); // 是否正在通话中
const called = ref(false); // 是否为被呼叫方
const socket = ref(); // Socket.IO实例（信令通道）
const localVideo = ref(); // 本地视频DOM元素
const localStream = ref(); // 本地音视频流
const remoteVideo = ref(); // 远程视频DOM元素
const peer = ref(null); // RTCPeerConnection实例（WebRTC核心对象）
const iceCandidateQueue = ref([]); // 缓存ICE候选者（等待远程描述准备好后处理）

/**
 * 获取本地音视频流并绑定到本地视频元素
 * 作用：访问用户摄像头和麦克风，为视频通话提供本地媒体源
 */
const getlocalStream = async () => {
  try {
    // 调用浏览器API获取音视频流（video和audio设为true表示同时获取）
    const stream = await navigator.mediaDevices.getUserMedia({
      video: true,
      audio: true,
    });
    // 将流绑定到本地视频元素
    localVideo.value.srcObject = stream;
    // 如果视频处于暂停状态，尝试播放（处理自动播放限制）
    if (localVideo.value.paused) {
      await localVideo.value
        .play()
        .catch((err) => console.warn("本地视频播放警告:", err));
    }
    // 保存流引用供后续使用（如添加到PeerConnection）
    localStream.value = stream;
    return stream;
  } catch (error) {
    console.error("获取本地流失败:", error);
    alert("请授予摄像头和麦克风权限");
  }
};

// 固定房间号（实际应用中可改为用户输入）
const roomId = "0001";

/**
 * 组件挂载时初始化Socket连接和信令事件
 * 作用：建立与信令服务器的连接，注册各种信令消息的处理逻辑
 */
onMounted(() => {
  // 连接信令服务器（确保服务端已启动在3000端口）
  const sock = io("http://localhost:3000");

  // 连接成功事件
  sock.on("connectionSuccess", () => {
    // 连接成功后加入指定房间
    sock.emit("joinRoom", roomId);
  });

  // 收到呼叫请求事件（被呼叫方触发）
  sock.on("callRemote", () => {
    // 避免自己呼叫自己
    if (!caller.value) {
      called.value = true; // 标记为被呼叫方
      calling.value = true; // 标记为通话中
      // 弹出接听确认框（用户交互触发，避免自动播放限制）
      ElMessageBox.confirm("有用户发起视频呼叫，是否接听？", "来电通知", {
        confirmButtonText: "接听",
        cancelButtonText: "拒接",
        type: "info",
      })
        .then(() => acceptCall()) // 接听呼叫
        .catch(() => hangUp()); // 拒接呼叫
    }
  });

  // 收到对方接听通知（呼叫方触发）
  sock.on("acceptCall", async () => {
    // 只有呼叫方且PeerConnection已初始化时处理
    if (caller.value && peer.value) {
      // 监听ICE候选者生成事件（用于网络地址交换）
      peer.value.onicecandidate = (e) => {
        if (e.candidate) {
          // 发送ICE候选者给对方（包含必要的网络信息）
          sock.emit("sendCandidate", {
            roomId,
            candidate: {
              candidate: e.candidate.candidate, // 候选者字符串
              sdpMid: e.candidate.sdpMid, // 媒体流标识
              sdpMLineIndex: e.candidate.sdpMLineIndex, // 媒体流索引
            },
          });
        }
      };

      // 监听远程流事件（接收对方的音视频）
      peer.value.ontrack = (event) => {
        // 避免重复设置流（如果流已存在且ID相同则跳过）
        if (
          event.streams[0] &&
          (!remoteVideo.value.srcObject ||
            remoteVideo.value.srcObject.id !== event.streams[0].id)
        ) {
          // 将远程流绑定到远程视频元素
          remoteVideo.value.srcObject = event.streams[0];
          // 尝试播放远程视频
          remoteVideo.value
            .play()
            .catch((err) => console.warn("远程视频播放警告:", err));
        }
      };

      // 生成Offer（SDP描述）并发送给对方
      const offer = await peer.value.createOffer({
        offerToReceiveAudio: 1, // 表示愿意接收音频
        offerToReceiveVideo: 1, // 表示愿意接收视频
      });
      // 设置本地描述（保存自己的SDP）
      await peer.value.setLocalDescription(new RTCSessionDescription(offer));
      // 发送Offer给对方（通过信令服务器）
      sock.emit("sendOffer", { offer, roomId });
    }
  });

  // 收到对方发送的Offer（被呼叫方触发）
  sock.on("sendOffer", async (offer) => {
    // 只有被呼叫方需要处理Offer
    if (called.value) {
      // 初始化被呼叫方的PeerConnection（配置STUN服务器用于NAT穿透）
      peer.value = new RTCPeerConnection({
        iceServers: [{ urls: "stun:stun.l.google.com:19302" }],
      });
      // 获取本地流并添加到PeerConnection
      const st = await getlocalStream();

      // 监听ICE候选者生成事件
      peer.value.onicecandidate = (e) => {
        if (e.candidate) {
          // 发送ICE候选者给对方
          sock.emit("sendCandidate", {
            roomId,
            candidate: {
              candidate: e.candidate.candidate,
              sdpMid: e.candidate.sdpMid,
              sdpMLineIndex: e.candidate.sdpMLineIndex,
            },
          });
        }
      };

      // 监听远程流事件（接收呼叫方的音视频）
      peer.value.ontrack = (event) => {
        if (
          event.streams[0] &&
          (!remoteVideo.value.srcObject ||
            remoteVideo.value.srcObject.id !== event.streams[0].id)
        ) {
          remoteVideo.value.srcObject = event.streams[0];
          remoteVideo.value
            .play()
            .catch((err) => console.warn("远程视频播放警告:", err));
        }
      };

      // 将本地音视频轨道添加到PeerConnection（供对方接收）
      st.getTracks().forEach((track) => peer.value.addTrack(track, st));
      // 设置远程描述（保存对方的Offer）
      await peer.value.setRemoteDescription(new RTCSessionDescription(offer));
      console.log("接收方远程描述:", peer.value.remoteDescription);

      // 处理缓存的ICE候选者（如果有提前到达的候选者）
      while (iceCandidateQueue.value.length > 0) {
        const cachedCandidate = iceCandidateQueue.value.shift();
        try {
          const normalizedCandidate = normalizeIceCandidate(cachedCandidate);
          if (normalizedCandidate) {
            await peer.value.addIceCandidate(
              new RTCIceCandidate(normalizedCandidate)
            );
            console.log("缓存ICE候选者添加成功");
          } else {
            console.warn("无法标准化的缓存ICE候选者:", cachedCandidate);
          }
        } catch (e) {
          console.error("缓存ICE候选者添加失败:", e);
        }
      }

      // 生成Answer（应答SDP）并发送给对方
      const answer = await peer.value.createAnswer();
      await peer.value.setLocalDescription(new RTCSessionDescription(answer));
      sock.emit("sendAnswer", { answer, roomId });
    }
  });

  // 收到对方发送的Answer（呼叫方触发）
  sock.on("sendAnswer", async (answer) => {
    // 只有呼叫方且PeerConnection已初始化时处理
    if (caller.value && peer.value) {
      // 设置远程描述（保存对方的Answer）
      await peer.value.setRemoteDescription(new RTCSessionDescription(answer));
      console.log("呼叫方远程描述:", peer.value.remoteDescription);

      // 处理缓存的ICE候选者
      while (iceCandidateQueue.value.length > 0) {
        const cachedCandidate = iceCandidateQueue.value.shift();
        try {
          const normalizedCandidate = normalizeIceCandidate(cachedCandidate);
          if (normalizedCandidate) {
            await peer.value.addIceCandidate(
              new RTCIceCandidate(normalizedCandidate)
            );
            console.log("缓存ICE候选者添加成功");
          } else {
            console.warn("无法标准化的缓存ICE候选者:", cachedCandidate);
          }
        } catch (e) {
          console.error("缓存ICE候选者添加失败:", e);
        }
      }
    }
  });

  // 收到对方发送的ICE候选者（双方都会触发）
  sock.on("sendCandidate", async (data) => {
    let candidateData = data?.candidate;
    if (!candidateData) {
      console.warn("收到空的ICE候选者");
      return;
    }

    // 标准化候选者格式（兼容不同格式的候选者数据）
    const normalizedCandidate = normalizeIceCandidate(candidateData);
    if (!normalizedCandidate) {
      console.warn("无效的ICE候选者:", candidateData);
      return;
    }

    // 如果PeerConnection未初始化，先缓存候选者
    if (!peer.value) {
      iceCandidateQueue.value.push(normalizedCandidate);
      console.log("Peer未初始化，缓存ICE候选者");
      return;
    }

    // 如果远程描述未设置（SDP协商未完成），先缓存候选者
    if (!peer.value.remoteDescription) {
      iceCandidateQueue.value.push(normalizedCandidate);
      console.log("远程描述未设置，缓存ICE候选者");
      return;
    }

    // 尝试添加ICE候选者（建立网络连接）
    try {
      await peer.value.addIceCandidate(
        new RTCIceCandidate(normalizedCandidate)
      );
      console.log("ICE候选者添加成功");
    } catch (e) {
      console.error("ICE候选者添加失败:", e);
    }
  });

  /**
   * 标准化ICE候选者格式
   * 作用：兼容字符串格式和不完整的对象格式，转换为标准RTCIceCandidateInit对象
   */
  const normalizeIceCandidate = (candidate) => {
    // 1. 如果是标准对象格式（包含三个必要字段），直接返回
    if (
      typeof candidate === "object" &&
      candidate.candidate &&
      candidate.sdpMid !== undefined &&
      candidate.sdpMLineIndex !== undefined
    ) {
      return candidate;
    }

    // 2. 如果是字符串格式（如"candidate:xxx..."），包装为对象
    if (typeof candidate === "string" && candidate.startsWith("candidate:")) {
      return {
        candidate: candidate,
        sdpMid: "", // 默认为空字符串（兼容多数场景）
        sdpMLineIndex: 0, // 默认索引（0通常为音频，1为视频）
      };
    }

    // 3. 其他格式返回null（无效候选者）
    return null;
  };

  // 保存Socket实例供外部方法使用
  socket.value = sock;
});

/**
 * 发起视频呼叫
 * 作用：初始化呼叫方的PeerConnection，获取本地流，通知对方有呼叫
 */
const callRemote = async () => {
  caller.value = true; // 标记为呼叫方
  calling.value = true; // 标记为通话中
  // 获取本地流（触发权限请求）
  await getlocalStream();

  // 初始化呼叫方的PeerConnection
  peer.value = new RTCPeerConnection({
    iceServers: [{ urls: "stun:stun.l.google.com:19302" }],
  });

  // 将本地流的音视频轨道添加到PeerConnection
  localStream.value.getTracks().forEach((track) => {
    peer.value.addTrack(track, localStream.value);
  });

  // 发送呼叫请求给房间内的其他用户
  socket.value.emit("callRemote", roomId);
};

/**
 * 接听呼叫
 * 作用：通知呼叫方已接听，准备接收Offer
 */
const acceptCall = () => {
  socket.value.emit("acceptCall", roomId);
};

/**
 * 挂断或拒接呼叫
 * 作用：清理媒体流、关闭PeerConnection，重置通话状态
 */
const hangUp = () => {
  // 重置通话状态
  calling.value = false;
  caller.value = false;
  called.value = false;

  // 停止本地流（释放摄像头/麦克风）
  if (localStream.value) {
    localStream.value.getTracks().forEach((track) => track.stop());
    localStream.value = null;
  }

  // 关闭PeerConnection（释放WebRTC资源）
  if (peer.value) {
    peer.value.close();
    peer.value = null;
  }

  // 清空视频元素的流（停止播放）
  if (localVideo.value) {
    localVideo.value.srcObject = null;
  }
  if (remoteVideo.value) {
    remoteVideo.value.srcObject = null;
  }

  console.log("挂断/拒绝视频请求");
};
</script>

<style scoped>
.content {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
}

#callerPlay {
  background-color: #000; /* 本地视频背景为黑色 */
}

#remoteVideo {
  background-color: firebrick; /* 远程视频背景为火砖红 */
  position: absolute;
  top: 0;
  right: 0; /* 远程视频固定在右上角 */
}
</style>