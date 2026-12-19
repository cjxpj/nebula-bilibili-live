# bili_room_add

面板事件：添加监听直播间，接受 `{input, remark?}`（`input` 可为房间号或直播间链接，也兼容 `room_id`）；先调用 B站接口校验房间并写入基线状态。
