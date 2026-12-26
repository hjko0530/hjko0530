# Hi, I'm Han-Jun Ko 👋

I'm a senior in Electrical Engineering at National Taiwan University. I work on **vision-language models whose reasoning stays faithful to what they see and do**, for physical reasoning and robotics.

[Personal Website](https://hjko0530.github.io) · [Paper](https://arxiv.org/abs/2607.06522) · [Email](mailto:hjkenko93@gmail.com)

## Research

**[VAORA](https://github.com/vaora-proj/VAORA)** · ICML 2026 Workshop on RL from World Feedback · first author

A reinforcement learning reward that checks a model's reasoning against a physics simulator. It raised Qwen3-VL-8B to 52.6% on unseen PHYRE tasks, above Gemini 3.1 Pro (50.9%). [Project page](https://vaora-proj.github.io/)

**[VLM Prior Hallucination](https://github.com/hjko0530/vlm-prior-hallucination)** · UC Irvine, advised by Prof. Ian Harris · Summer 2026

When an image is unclear, a vision-language model often answers from what it learned in pretraining, not from what it sees. I steer the model's internal activations to correct this. On images that contradict common sense (CDH-Bench), accuracy for Qwen2.5-VL-7B rose from 44.8% to 51.8% when blurred and from 61.8% to 65.2% when clear.

## Course and team projects

| Project | What it does | Built with |
|---|---|---|
| [4D reconstruction from generated video](https://github.com/murphy-cthsu/EV_Final_Project) (team) | Freezes a clean 3D Gaussian scene and learns only its part-rigid motion, so noise in the generated video doesn't distort the shape | PyTorch, Gaussian Splatting |
| [Driving corner cases with VLMs](https://github.com/DLCV-Fall-2024/DLCV-Fall-2024-Final-1-haooowajiayouahhh) (team) | Improves LLaVA-1.5-7B on unusual road scenes with detection, depth, retrieval and LoRA | PyTorch, LLaVA, Grounding DINO |
| [VLM agent for Virtual Tools](https://github.com/hjko0530/tool_game) (team) | Lets a VLM propose, simulate and refine actions in a physics puzzle game; built on k-r-allen/tool-games | Python, OpenAI and Gemini APIs |
| [Stage light controller](https://github.com/hjko0530/RPi-Finite-State-Machine) (team) | State machine that plays, pauses and stops LED costumes for NTUEE Light Dance | C++, Raspberry Pi |
| [Load-balancing proxy](https://github.com/hjko0530/IIC_term_project) | HTTP proxy with caching, round robin and sticky sessions, written on raw sockets | Python |

## Coursework

Introduction to FinTech (Spring 2024): [smart contracts](https://github.com/hjko0530/Homework-1) · [Uniswap V2 arbitrage](https://github.com/hjko0530/Homework-2) · [portfolio optimization](https://github.com/hjko0530/Homework-3)
