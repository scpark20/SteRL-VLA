<p align="center"><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html"><img src="images/cover.png" width="100%" alt="VLA에 적용된 강화학습 기법 총정리 교과서"></a></p>

<p align="center">
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html"><img src="images/btn_book.png" height="44" alt="책 읽기"></a>&nbsp;&nbsp;
<a href="https://scpark20.github.io/SteRL-VLA/pi_rl.html"><img src="images/btn_pi.png" height="44" alt="π 논문의 강화학습"></a>
</p>

# VLA에 적용된 강화학습 기법 총정리 교과서

VLA는 카메라를 보고 말을 알아들어 로봇을 움직이는 model입니다. 사람을 따라 배운 VLA를 강화학습으로 더 잘하게 만드는 방법 스무 가지를 다룹니다. 방법마다 이야기, 식의 유도, tensor shape를 적은 수도코드와 실제 코드, 장단점이 있습니다.

> 페이지 주소: **<https://scpark20.github.io/SteRL-VLA/vla_rl_book.html>**

## 차례

장이나 절을 누르면 책의 그 자리가 바로 열립니다.

<table>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c1">1. VLA를 강화학습으로 보기</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s1.1">1.1 VLA가 하는 일</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s1.2">1.2 로봇의 일을 강화학습의 말로</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s1.3">1.3 이 책의 작은 로봇</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s1.4">1.4 action을 내는 두 가지 길: token과 flow</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s1.5">1.5 policy를 고치는 길 여섯 갈래</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c2">2. 좋았던 action의 확률을 올린다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.1">2.1 REINFORCE</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.2">2.2 PPO와 GAE</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.3">2.3 RLOO</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.4">2.4 GRPO</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.5">2.5 GSPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c3">3. flow policy를 고친다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.1">3.1 무엇이 막혀 있나</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.2">3.2 ReinFlow</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.3">3.3 FPO</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.4">3.4 π-StepNFT</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c4">4. 둘을 비교해 배운다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s4.1">4.1 DPO</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s4.2">4.2 TPO</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c5">5. Q를 배워 겪은 것을 다시 쓴다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.1">5.1 TD3와 잔차</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.2">5.2 SAC와 noise 고르기</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.3">5.3 RLPD와 HIL-SERL</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c6">6. 쌓아 둔 기록에서 배운다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.1">6.1 AWR</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.2">6.2 CQL</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.3">6.3 IQL</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.4">6.4 Cal-QL</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.5">6.5 RECAP</a></p>
</td>
</tr>
<tr>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c7">7. 앞을 내다본다</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s7.1">7.1 World model 안에서 PPO</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s7.2">7.2 MCTS</a></p>
</td>
<td width="500" valign="top">
<h3><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#c8">8. 스무 가지 총정리</a></h3>
<p><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s8.1">8.1 무엇이 필요한가</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s8.2">8.2 작은 로봇의 성적</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s8.3">8.3 어떤 VLA가 썼나</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s8.4">8.4 무엇을 고를까</a><br>
<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s8.5">8.5 공부하는 순서</a></p>
</td>
</tr>
</table>

## 작은 로봇으로 돌려 본 성공률

책에서 만든 작은 로봇으로 직접 돌려 잰 값입니다. 5번 배운 것의 평균입니다. 진짜 VLA에서의 순위가 아니고, 들인 것도 방법마다 다릅니다.

<a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s8.2"><picture><source media="(prefers-color-scheme: dark)" srcset="images/result_dark.png"><img src="images/result_light.png" width="100%" alt="방법마다 배우기 전과 배운 뒤의 성공률"></picture></a>

## 스무 가지 방법

| 절 | 방법 | 한 줄로 | 논문 | 코드 |
|---|---|---|---|---|
| [2.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.1) | **REINFORCE** | 좋았던 action의 확률을 올린다 |  | [examples](https://github.com/pytorch/examples/blob/acc295dc7b90714f1bf47f06004fc19a7fe235c4/reinforcement_learning/reinforce.py#L63-L79) |
| [2.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.2) | **PPO + GAE** | 예전 policy에서 멀리 가지 않게 고친다 | [PPO](https://arxiv.org/abs/1707.06347)<br>[GAE](https://arxiv.org/abs/1506.02438) | [RLinf](https://github.com/RLinf/RLinf/blob/6bdb3a99864dc93bb5076e5167118ca78e97d066/rlinf/algorithms/losses.py#L346-L360) |
| [2.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.3) | **RLOO** | critic 없이 나머지의 평균과 비교한다 | [RLOO](https://arxiv.org/abs/2402.14740) | [trl](https://github.com/huggingface/trl/blob/6ec105785ffd5342f35b673062b1eeaa959be29e/trl/trainer/rloo_trainer.py#L1945-L1950) |
| [2.4](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.4) | **GRPO** | 같은 자리에서 해 본 묶음 안에서 비교한다 | [GRPO](https://arxiv.org/abs/2402.03300) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/grpo_trainer.py#L3135-L3500) |
| [2.5](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.5) | **GSPO** | ratio를 token마다가 아니라 전체에 하나만 둔다 | [GSPO](https://arxiv.org/abs/2507.18071) | [trl](https://github.com/huggingface/trl/blob/651791eb03249025d946a7a951d9fdc3ece28ec7/trl/trainer/grpo_trainer.py#L3462-L3500) |
| [3.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.2) | **ReinFlow** | 걸음마다 noise를 섞어 확률을 셀 수 있게 만든다 | [ReinFlow](https://arxiv.org/abs/2505.22094) | [ReinFlow](https://github.com/ReinFlow/ReinFlow/blob/32235bcdb20b09a19bf0ee035165b23bfb1ca73a/model/flow/ft_ppo/ppoflow.py#L252-L271) |
| [3.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.3) | **FPO** | flow matching loss로 확률을 대신한다 | [FPO](https://arxiv.org/abs/2510.09976) | [FPO](https://github.com/tuotuoLyu/FPO/blob/f0e545bcb9b397f9122c9889117e4a64fb8891fe/jaxrl2/agents/pixel_fpo/fpo_math.py#L30-L58) |
| [3.4](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.4) | **π-StepNFT** | 잘한 것은 따라 하고 못한 것에서는 멀어진다 | [π-StepNFT](https://arxiv.org/abs/2603.02083) | [pi-StepNFT](https://github.com/wangst0181/pi-StepNFT/blob/1598dcfc2b38f2921e7adcf1c756060ae54916a9/rlinf/algorithms/losses.py#L361-L426) |
| [4.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s4.1) | **DPO** | 둘을 비교한 결과로 policy를 바로 고친다 | [DPO](https://arxiv.org/abs/2305.18290) | [GRAPE](https://github.com/aiming-lab/GRAPE/blob/89986c7556f7bd25c93f600a0f321d63703a9bbd/TPO-Train/finetune.py#L437-L454) |
| [4.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s4.2) | **TPO** | DPO를 판 전체에 쓴다 | [GRAPE](https://arxiv.org/abs/2411.19309) | [GRAPE](https://github.com/aiming-lab/GRAPE/blob/89986c7556f7bd25c93f600a0f321d63703a9bbd/TPO-Train/finetune.py#L833-L842) |
| [5.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.1) | **TD3와 잔차** | VLA는 그대로 두고 덧붙일 움직임만 배운다 | [TD3](https://arxiv.org/abs/1802.09477)<br>[RL Token](https://arxiv.org/abs/2604.23073) | [RLinf](https://github.com/RLinf/RLinf/blob/6bdb3a99864dc93bb5076e5167118ca78e97d066/rlinf/algorithms/prefix_off_policy/td3.py#L106-L117) |
| [5.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.2) | **SAC, DSRL** | VLA에 넣을 noise를 고르는 법을 배운다 | [SAC](https://arxiv.org/abs/1801.01290)<br>[DSRL](https://arxiv.org/abs/2506.15799) | [dsrl_pi0](https://github.com/nakamotoo/dsrl_pi0/blob/7f48937d4553e95244cd81c79236a3256df80597/examples/train_utils_sim.py#L237-L244) |
| [5.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.3) | **RLPD, HIL-SERL** | 절반은 시범에서 꺼내 배우고 사람이 끼어들어 돕는다 | [RLPD](https://arxiv.org/abs/2302.02948)<br>[HIL-SERL](https://arxiv.org/abs/2410.21845) | [hil-serl](https://github.com/rail-berkeley/hil-serl/blob/c32939bccb65f3b8c43a9f9add3d322d4ab0264a/examples/train_rlpd.py#L319-L338) |
| [6.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.1) | **AWR** | 기록을 따라 하되 좋았던 것은 크게 배운다 | [AWR](https://arxiv.org/abs/1910.00177) | [awr](https://github.com/xbpeng/awr/blob/831442fb8d4c24bd200667cbc5e458c7657effc2/learning/awr_agent.py#L396-L415) |
| [6.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.2) | **CQL** | 기록에 없는 움직임의 Q를 누른다 | [CQL](https://arxiv.org/abs/2006.04779) | [CORL](https://github.com/tinkoff-ai/CORL/blob/6afec90484bbf47dee05fdf525e26a3ebe028e9b/algorithms/finetune/cql.py#L672-L752) |
| [6.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.3) | **IQL** | 기록에 없는 움직임은 아예 묻지 않는다 | [IQL](https://arxiv.org/abs/2110.06169) | [CORL](https://github.com/tinkoff-ai/CORL/blob/6afec90484bbf47dee05fdf525e26a3ebe028e9b/algorithms/finetune/iql.py#L283-L508) |
| [6.4](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.4) | **Cal-QL** | 기록 다음에 움직여 배울 때 나빠지지 않게 한다 | [Cal-QL](https://arxiv.org/abs/2303.05479) | [CORL](https://github.com/tinkoff-ai/CORL/blob/6afec90484bbf47dee05fdf525e26a3ebe028e9b/algorithms/finetune/cal_ql.py#L736-L759) |
| [6.5](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.5) | **RECAP** | advantage를 조건으로 넣어 좋은 움직임을 부른다 | [π*0.6](https://arxiv.org/abs/2511.14759) | [Evo-RL](https://github.com/MINT-SJTU/Evo-RL/blob/b1009248c270515946b96ca90ae5a156f103c637/src/lerobot/scripts/lerobot_value_infer.py#L276-L318) |
| [7.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s7.1) | **World model + PPO** | 로봇 대신 world model 안에서 배운다 | [VLA-MBPO](https://arxiv.org/abs/2603.20607) | [RLinf](https://github.com/RLinf/RLinf/blob/6bdb3a99864dc93bb5076e5167118ca78e97d066/rlinf/envs/sim/world_model/env.py#L676-L691) |
| [7.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s7.2) | **MCTS** | 움직이기 전에 갈라지는 앞날을 뒤진다 | [VLAPS](https://arxiv.org/abs/2508.12211) | [vlaps](https://github.com/cyrusneary/vlaps/blob/8ad477cce90986177fcae8a5947e95d532eaae42/VLAPS/vlaps/agents/vlaps_agent.py#L366-L410) |

## 어떤 VLA가 썼나

숫자는 각 논문이 자기 문제에서 잰 것이라 논문끼리 비교할 수 없습니다.

| 방법 | 논문 | VLA | 무엇을 했고 얼마나 나아졌나 |
|---|---|---|---|
| REINFORCE | [Self-Improving Embodied Foundation Models](https://arxiv.org/abs/2509.15155) | PaLI 3B | 남은 걸음을 맞히는 model로 점수를 만든다 |
| PPO | [πRL](https://arxiv.org/abs/2510.25889) | π0, π0.5 | 걸음마다 noise를 섞어 확률을 만들고 PPO로 고친다 |
| PPO | [RLVLA](https://arxiv.org/abs/2505.19789) | OpenVLA | PPO가 GRPO와 DPO보다 나았다 |
| RLOO | [RIPT-VLA](https://arxiv.org/abs/2505.17016) | OpenVLA-OFT, QueST | LIBERO 평균 97.5%, 시범 하나로 4% → 97% |
| GRPO | [TGRPO](https://arxiv.org/abs/2506.08440) | OpenVLA | 판 전체와 걸음마다의 A를 섞는다 |
| GRPO | [Z-1](https://arxiv.org/abs/2606.31846) | π0.5 | RoboCasa 24가지 일 80.6%, 13.2%포인트 상승 |
| GSPO | [OmniVLA-RL](https://arxiv.org/abs/2604.17706) | flow VLA | LIBERO 평균 97.6% |
| ReinFlow | [RL-Co](https://arxiv.org/abs/2602.12628) | π0.5 | 진짜 로봇 성공률 20% 상승 |
| FPO | [FPO](https://arxiv.org/abs/2510.09976) | π0 | LIBERO와 ALOHA simulator에서 상승 |
| π-StepNFT | [π-StepNFT](https://arxiv.org/abs/2603.02083) | π0, π0.5 | LIBERO 57.6 → 92.0%, 77.1 → 94.0% |
| TPO | [GRAPE](https://arxiv.org/abs/2411.19309) | OpenVLA | 배운 일 51.79%, 처음 보는 일 58.20% 상승 |
| TPO | [StARe-VLA](https://arxiv.org/abs/2512.05107) | OpenVLA, π0.5 | 일을 단계로 나눠 TPO 다음에 PPO |
| TD3 | [RL Token](https://arxiv.org/abs/2604.23073) | π0.6 | 나사 끼우기 20% → 65%, 어려운 구간 3배 빠르게 |
| 잔차 | [Object-centric residual RL](https://arxiv.org/abs/2606.18953) | VLA | 진짜 로봇 다섯 가지 일 42% → 76% |
| DSRL | [DSRL](https://arxiv.org/abs/2506.15799) | π0 | 토스터 켜기 20번 중 5 → 18번 |
| DSRL | [GR-RL](https://arxiv.org/abs/2512.01801) | GR-3 | 신발 끈 꿰기 83.3% |
| HIL-SERL | [RLDG](https://arxiv.org/abs/2412.09858) | OpenVLA, Octo | RL policy를 선생으로. 성공률이 40%까지 높다 |
| AWR | [ALOE](https://arxiv.org/abs/2602.12691) | π0.5 | 진짜 로봇 네 가지 일 |
| CQL | [GeRM](https://arxiv.org/abs/2403.13358) | 네발 로봇 VLA | 시범과 썩 잘하지 못한 기록을 함께 |
| IQL | [LWD](https://arxiv.org/abs/2605.00416) | 두 팔 로봇 VLA | 16대의 기록으로 여덟 가지 일 평균 95% |
| IQL | [Green-VLA](https://arxiv.org/abs/2602.00919) | Green-VLA | Q로 기록을 다듬어 다시 따라 배운다 |
| Cal-QL | [ConRFT](https://arxiv.org/abs/2502.05450) | Octo | 진짜 로봇 여덟 가지 일 평균 96.3% |
| Cal-QL | [CO-RFT](https://arxiv.org/abs/2508.02219) | RoboVLMs | 시범 30~60개, 따라 배운 것보다 57% 상승 |
| Cal-QL | [PA-RL](https://arxiv.org/abs/2412.06685) | OpenVLA | 진짜 로봇에서 40분에 40% → 70% |
| RECAP | [π*0.6](https://arxiv.org/abs/2511.14759) | π0.6 | 에스프레소 13시간, 실패는 절반쯤 |
| World model | [VLA-MBPO](https://arxiv.org/abs/2603.20607) | π0.5 | 기록의 아무 자리에서 짧게 상상한다 |
| MCTS | [VLAPS](https://arxiv.org/abs/2508.12211) | Octo 계열 | simulator 안에서 내다본다. 많게는 67%포인트 상승 |
| MCTS | [VLA-Reasoner](https://arxiv.org/abs/2509.22643) | OpenVLA | LIBERO 76.0% → 81.0% |

## 동영상

그림을 누르면 재생됩니다. 모두 한국어 음성이 들어 있습니다.

<table>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/1.3_small_robot.mp4"><img src="images/1.3_small_robot.webp" alt="이 책의 작은 로봇"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s1.3">1.3</a> 이 책의 작은 로봇</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/2.2_reinforce_ppo.mp4"><img src="images/2.2_reinforce_ppo.webp" alt="REINFORCE와 PPO"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.2">2.2</a> REINFORCE와 PPO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/2.5_grpo_gspo.mp4"><img src="images/2.5_grpo_gspo.webp" alt="GRPO와 GSPO"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.5">2.5</a> GRPO와 GSPO</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/3.4_flow_rl.mp4"><img src="images/3.4_flow_rl.webp" alt="flow policy를 고치는 세 방법"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.4">3.4</a> flow policy를 고치는 세 방법</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/4.2_dpo_tpo.mp4"><img src="images/4.2_dpo_tpo.webp" alt="DPO와 TPO"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s4.2">4.2</a> DPO와 TPO</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/5.3_q_learning.mp4"><img src="images/5.3_q_learning.webp" alt="TD3, SAC, RLPD"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.3">5.3</a> TD3, SAC, RLPD</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/6.5_offline.mp4"><img src="images/6.5_offline.webp" alt="쌓아 둔 기록에서 배우기"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.5">6.5</a> 쌓아 둔 기록에서 배우기</td>
<td width="33%" valign="top"><a href="https://scpark20.github.io/SteRL-VLA/videos/7.2_mcts.mp4"><img src="images/7.2_mcts.webp" alt="World model과 MCTS"></a><br><a href="https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s7.2">7.2</a> World model과 MCTS</td>
</tr>
</table>

## 같이 있는 것

- [pi_rl.html](https://scpark20.github.io/SteRL-VLA/pi_rl.html): π 논문들에 쓰인 강화학습 기법 설명

## 내려받아 보기

```bash
git clone https://github.com/scpark20/SteRL-VLA.git
```

`vla_rl_book.html`을 브라우저로 엽니다. 글꼴과 수식은 파일 안에 있고 동영상은 `videos/`에서 읽으므로 인터넷 없이도 보입니다.

## 코드의 출처와 라이선스

책의 코드는 아래 저장소에서 가져왔습니다. 저작권 표시와 라이선스 전문은 책 맨 아래에 있습니다.

| 저장소 | 쓰인 절 |
|---|---|
| [pytorch/examples](https://github.com/pytorch/examples) | [2.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.1) |
| [RLinf/RLinf](https://github.com/RLinf/RLinf) | [2.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.2), [5.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.1), [7.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s7.1) |
| [huggingface/trl](https://github.com/huggingface/trl) | [2.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.3), [2.4](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.4), [2.5](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s2.5) |
| [ReinFlow/ReinFlow](https://github.com/ReinFlow/ReinFlow) | [3.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.2) |
| [tuotuoLyu/FPO](https://github.com/tuotuoLyu/FPO) | [3.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.3) |
| [wangst0181/pi-StepNFT](https://github.com/wangst0181/pi-StepNFT) | [3.4](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s3.4) |
| [aiming-lab/GRAPE](https://github.com/aiming-lab/GRAPE) | [4.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s4.1), [4.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s4.2) |
| [nakamotoo/dsrl_pi0](https://github.com/nakamotoo/dsrl_pi0) | [5.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.2) |
| [rail-berkeley/hil-serl](https://github.com/rail-berkeley/hil-serl) | [5.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s5.3) |
| [xbpeng/awr](https://github.com/xbpeng/awr) | [6.1](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.1) |
| [tinkoff-ai/CORL](https://github.com/tinkoff-ai/CORL) | [6.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.2), [6.3](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.3), [6.4](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.4) |
| [MINT-SJTU/Evo-RL](https://github.com/MINT-SJTU/Evo-RL) | [6.5](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s6.5) |
| [cyrusneary/vlaps](https://github.com/cyrusneary/vlaps) | [7.2](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html#s7.2) |


## SteRL 시리즈

| 책 | 내용 | 저장소 |
|---|---|---|
| [강화학습 총정리 교과서](https://scpark20.github.io/SteRL-AllinOne/allinone_rl_book.html) | 아래 네 권을 한 권으로 엮은 책 | [SteRL-AllinOne](https://github.com/scpark20/SteRL-AllinOne) |
| [밑바닥부터 시작하는 강화학습](https://scpark20.github.io/SteRL/rl_book.html) | 강화학습의 기초. Bandit부터 PPO, SAC, DreamerV3까지 | [SteRL](https://github.com/scpark20/SteRL) |
| [VLA에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-VLA/vla_rl_book.html) | 로봇을 움직이는 VLA에 쓰인 강화학습 | 이 저장소 |
| [LLM에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-LLM/llm_rl_book.html) | LLM에 쓰인 강화학습 | [SteRL-LLM](https://github.com/scpark20/SteRL-LLM) |
| [Media Generation에 적용된 강화학습 기법 총정리 교과서](https://scpark20.github.io/SteRL-Media/media_rl_book.html) | 그림, 소리, 영상을 만드는 model에 쓰인 강화학습 | [SteRL-Media](https://github.com/scpark20/SteRL-Media) |
