# FFmpeg 示例

这个仓库保存了 FFmpeg 的解封装、封装、转封装和采集等 C++ 示例。解决方案的程序入口是
[`ffmpeg_streamer.cpp`](ffmpeg_sample/ffmpeg_streamer.cpp)，把视频封装成 FLV 文件或推送到 RTMP 地址。

## 构建 Windows 示例

仓库随附 32 位 DLL 和导入库。使用 Visual Studio 的 v141 C++ 工具集和 Windows 10 SDK
10.0.17763.0，选择解决方案的 `Debug | x86` 配置。以下命令在仓库根目录的 Developer PowerShell 中运行。

```powershell
msbuild .\ffmpeg_sample.sln /p:Configuration=Debug /p:Platform=x86
$env:Path = "$((Resolve-Path .\ffmpeg_sample).Path);$env:Path"
```

PATH 中的 `ffmpeg_sample` 子目录让程序能加载随仓库附带的 DLL。

## 运行

使用仓库附带的 MP4 验证本地转封装，并为输出选择一个新文件名。

```powershell
.\Debug\ffmpeg_sample.exe ".\ffmpeg_sample\cuc_ieschool.mp4" ".\sample-output.flv"
```

推流时把第二个参数换成你自己的 RTMP 发布地址。程序会复制编码后的数据包并以视频时间戳控制发送速度，
输入应包含视频轨，且流的编码需要与 FLV 兼容。

成功返回退出码 `0`，打开、读取或写入失败返回 `1`，参数错误返回 `2`。
