# 恒星大气

## 引言

- 观测方式：

    光谱分析 Spectroscopic analyses (elemental abundances)

    光度分析 Photometric analyses (HR diagram, structure and evolution)

- 恒星大气 stellar atmosphere

    恒星内部 stellar interior

- 恒星大气参数 $T_{\rm eff},\log g,[{\rm X}_i/{\rm H}],v_{\rm rot},\sin i,\cdots$

    恒星结构参数 $M,L,X,Y,Z,R,v_{\rm rot},t,\cdots$

- 基本任务：

    建立恒星大气模型

    恒星连续光谱研究

    恒星吸收线光谱研究

    恒星发射线光谱研究

    恒星大气化学组成

- 预备知识：

    黑体辐射的斯特藩-玻尔兹曼定律 (Stefan-Boltzmann Law) $L=\sigma T^4,\sigma=5.67\times10^{-8}{\rm W}\cdot{\rm m}^{-2}\cdot{\rm K}^{-4}$

    维恩位移定律 (Wien's law) $T\lambda_m=b=2.898\times10^{-3}{\rm m}\cdot{\rm K}$

    普朗克黑体辐射公式
    $$
    I_\nu(T){\rm d}\nu=\frac{2\pi h\nu^3}{c^2}\frac{{\rm d}\nu}{{\rm e}^{h\nu/kT}-1}
    $$
    $$
    I_\lambda(T){\rm d}\lambda=\frac{2\pi hc^3}{\lambda^5}\frac{{\rm d}\lambda}{{\rm e}^{hc/\lambda kT}-1}
    $$

## 恒星的基本观测特性

### 恒星的光度

- 光度 (luminosity) $L$
- 亮度 (brightness) $I$
- 视星等 (apparent magnitude) $m_v$
    $$
    \frac{I_B}{I_A}=100^{(m_{v,A}-m_{v,B})/5}\Rightarrow \frac{2}{5}(m_{v,A}-m_{v,B})=\log\frac{I_B}{I_A}
    $$
    $$
    m_{v,A}-m_{v,B}=-\frac{5}{2}\log\frac{I_A}{I_B}
    $$
- 绝对星等 (absolute magnitude) $M_v$
    $$
    M_v-m_V=-\frac{5}{2}\log\frac{L/[4\pi\cdot(10\,{\rm pc})^2]}{L/(4\pi d^2)}=-5\log d+5
    $$
    光度-绝对星等关系
    $$
    \log\frac{L_\star}{L_\odot}=\frac{2}{5}\cdot(M_\odot-M_\star)
    $$
    对于一颗恒星 （考虑消光 $A$ ）
    $$
    M-m=5-5\log d[{\rm pc}]-A
    $$

### 恒星的有效温度

- 将恒星辐射等价为黑体辐射对应的温度为有效温度
    $$
    L=4\pi R^2\sigma T_{\rm eff}^4
    $$

### 恒星的分类

- 光谱分类（ Harvard 光谱分类）： OBAFGKM + 数字0-9

- 光度型和 MK 分类法（ Yerkes 光谱分类）：

    谱线宽度可以反映光度高低。$L\leftarrow R\rightarrow g\rightarrow P\rightarrow\Delta\lambda$

    | 光度型 | 恒星演化阶段 |
    |:---:|:---:|
    | I 型 | 超巨星 |
    | II 型 | 亮巨星 |
    | III 型 | 巨星 |
    | IV 型 | 亚巨星 |
    | V 型 | 矮星 |
    | VI 型 | 亚矮星 |
    | VII 型 | 白矮星 |

太阳是 G2V 型星

### HR 图

HR (Hertzsprung-Russell) diagram

color-magnitude diagram

luminosity/magnitude v.s. effective temperature/光谱型

## 辐射转移理论基础

### 热动平衡状态

- 温度是平衡状态的位移参量。

    处于热力学平衡状态的系统内各点温度 $T$ 相同，且不随时间变化。

- 电子速度分布：Maxwell 速度分布

    $$
    f(v){\rm d}v=4\pi v^2\left(\frac{m}{2\pi kT}\right)^{3/2}{\rm e}^{-mv^2/(2kT)}{\rm d}v
    $$

    most probable speed: $v_p=\sqrt{2kT/m}$

    average speed: $\langle v\rangle=\sqrt{8kT/\pi m}$

    r.m.s. speed: $v_{\rm rms}=\sqrt{3kT/m}$

- 原子激发：Boltzmann 公式

    占据数 $n_s$ ：单位体积中处于能级 $s$ 的原子数

    激发能 $\chi_s$ ：束缚态 $s$ 与基态 ($s=0$) 能量差

    热动平衡下，每一能级占据数满足玻尔兹曼公式
    $$
    n_s\propto g_s{\rm e}^{-\chi_s/kT}
    $$
    $g_s$ 是能级 $s$ 的简并度。

    不同激发态之间占据数之比
    $$
    \frac{n_s}{n_i}=\frac{g_s}{g_i}{\rm e}^{-\Delta\chi/kT}
    $$

    激发态 $s$ 与总数之比
    $$
    \frac{n_s}{n}=\frac{g_s}{U(T)}{\rm e}^{-\chi_s/kT}
    $$
    状态和 $U(T)=\sum_i g_i{\rm e}^{-\chi_i/kT}$

- 原子电离：Saha 公式

    第 $r$ 阶电离态：原子失去了 $r$ 个电子

    第 $r$ 阶电离态的电离能 $\chi_r$ ：从第 $r$ 阶电离态到第 $r+1$ 阶电离态所需能量

    记 $n_{r,0}$ 是第 $r$ 阶电离态的基态，对应简并度 $g_{r,0}$

    ${\rm d}n_{r+1,0}$ 为处于第 $r+1$ 电离态基态并且电离后电子具有动能 $p_e^2/(2m_e)$ 的原子数，对应简并度 ${\rm d}g(p_e)$

    由玻尔兹曼公式有
    $$
    \frac{\mathrm{d}n_{r+1,0}}{n_{r,0}}=\frac{\mathrm{d}g(p_e)}{g_{r,0}}{\rm e}^{-\left[\chi_r+p_e^2/(2m_e)\right]/kT}
    $$

    考虑电离出来电子态密度 ${\rm d}W$ 故 ${\rm d}g(p_e)=g_{r+1,0}{\rm d}W$ ，
    对所有可能电子动量积分有

    $$
    \frac{n_{r+1,0}}{n_{r,0}}n_e=\frac{g_{r+1,0}}{g_{r,0}}\cdot 2\cdot\frac{(2\pi m_ekT)^{3/2}}{h^3}{\rm e}^{-\chi_r/kT}
    $$
    对所有激发态求和得到 Saha 公式
    $$
    \frac{n_{r+1}}{n_r}n_e=\frac{U_{r+1}}{U_r}\cdot 2\cdot\frac{(2\pi m_ekT)^{3/2}}{h^3}{\rm e}^{-\chi_r/kT}
    $$
    其中第 $r$ 阶电离态的状态和 $U_r=\sum_s g_{r,s}{\rm e}^{-\chi_{r,s}/kT}$

- 热辐射场强：普朗克公式 $B_\nu(T)$

- 热发射和热吸收系数满足 Kirchhoff 定律
    $$
    \frac{\varepsilon_\nu}{\kappa_\nu}=B_\nu(T)
    $$

### 辐射场的基本特性

- 辐射强度 $I_\nu=\dfrac{\mathrm{d}E_\nu}{\cos\theta\,{\rm d}\sigma\,{\rm d}t\,{\rm d}\omega\,{\rm d}\nu}$

    平均辐射强度 $J_\nu=\dfrac{1}{4\pi}\oint I_\nu\,{\rm d}\omega$

    总辐射强度 $I=\int_0^\infty I_\nu\,{\rm d}\nu$

- 辐射能量密度 $u_\nu=\dfrac{1}{c}\oint I_\nu\,{\rm d}\omega=\dfrac{4\pi}{c}J_\nu$

    （热动平衡态有 $I_\nu=B_\nu(T)=\dfrac{cu_\nu}{4\pi}$）

- 辐射能流 $F_\nu=\oint I_\nu\cos\theta\,{\rm d}\omega$

    总辐射能流 $F_{\rm rad}=\int_0^\infty F_\nu\,{\rm d}\nu$

    （恒星光度 $L=4\pi R^2 F_{\rm rad}$）

- 辐射压强 $P_R(\nu)=\oint\dfrac{I_\nu}{c}\cos^2\theta\,{\rm d}\omega$

    总辐射压强 $P_R=\int_0^\infty P_R(\nu)$

    （热动平衡态有 $P_R=\dfrac{4\pi}{3c}I=\dfrac{1}{3}u$）

### 辐射与大气物质的相互作用

- 辐射与介质相互作用：

    （1）散射过程：

        在自由电子上的散射：汤姆孙散射和康普顿散射

        在束缚电荷上的散射：分子的瑞利散射

    （2）吸收过程：

        光致电离（束缚-自由跃迁）：从某频率开始的连续谱吸收

        光致激发（束缚-束缚跃迁）：谱线吸收

        轫致辐射（自由-自由跃迁）：连续谱吸收

    （3）发射过程：

        自发跃迁：发射光子各向同性

        感应跃迁：在入射辐射感应下复合，发射光子与入射光子方向相同

- 吸收系数 $\kappa_\nu$ : ${\rm d}I_\nu=-\rho \kappa_\nu I_\nu {\rm d}s$

    光深 (optical depth) $\tau_\nu=\int_0^s\kappa_\nu \rho\,{\rm d}s$

- 发射系数 $\eta_\nu$ : ${\rm d}I_\nu=\rho\eta_\nu{\rm d}s$

    源函数 $S_\nu\equiv \eta_\nu/\kappa_\nu$

### 辐射转移方程

- 一般辐射转移方程
    $$
    \frac{\mathrm{d}I_\nu}{\mathrm{d}s}=\eta_\nu-\kappa_\nu I_\nu
    $$

- 平面平行层：${\rm d}t=-\cos\theta{\rm d}s=-\mu{\rm d}s$ （光程 $s$ 从里向外，几何深度 $t$ 从外向里）

    （$\mu=\cos\theta<0$ 从外向内，$\mu=\cos\theta>0$ 从内向外）
    $$
    \frac{\mathrm{d}I_\nu}{\mathrm{d}s}=-\mu\frac{\mathrm{d}I_\nu}{\mathrm{d}t}
    $$
