# sim-rl-json-runner

JSON 驱动的通用强化学习训练壳。低代码页面只需输出包含 **observation_space / action_space / reward_spec**（及可选 **training**）的 JSON；后端按需合并训练预设并运行。

## 结构
- specs/: 示例 JSON 与（可选）Schema
- configs/: 后端训练预设与仿真适配常量
- src/: 四块模块骨架（obs_adapter / action_adapter / reward / tools）
- data/: 日志与 checkpoints

## 用法（后续将补充 runner 命令）
1) 建环境并安装依赖：pip install "ray[rllib]" torch "gymnasium[atari,accept-rom-license,mujoco]"
2) 复制 .env.example 为 .env 并填写 AFSIM 地址/场景/实体
3) 放置你的 JSON 到 specs/，后端将读取并运行
