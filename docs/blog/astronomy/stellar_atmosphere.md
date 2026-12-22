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

    光子的平均自由程 $\bar{s}$ 对应光深 $\langle \tau_\nu\rangle=1$

    $$
    \langle \tau_\nu\rangle=\int_0^\infty\tau_\nu \underbrace{p(\tau_\nu)}_{\text{non-absorption in } [0,\tau_\nu]}\,\overbrace{{\rm d}\tau_\nu}^{\text{absorption in }[\tau_\nu,\tau_\nu+{\rm d}\tau_\nu]}=\int_0^\infty\tau_\nu{\rm e}^{-\tau_\nu}\,{\rm d}\tau_\nu=1
    $$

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

## 物质函数

### 大气物质的不透明度

- 化学元素丰度：同一体积内某种元素的原子数目与氢原子数目之比

#### 原子的结构和模型

- Bohr model: had certain allowed orbits for electron

    Modern model has electron "cloud" rather than orbit

- 电子状态量子数 $(n,l,m_l,m_s)$

    $n$: 主量子数，量子化轨道半径 $n=1,2,3,\cdots$

    $l$: 角量子数，轨道角动量大小 $l=0,1,2,3,\cdots,n-1$

    $m_l$: 磁量子数，轨道角动量取向 $m_l=0,\pm1,\pm2,\cdots,\pm l$

    $m_s$: 自旋量子数，自旋取向 $m_s=\pm\dfrac{1}{2}$

- 能量只由 $n$ 确定，能级简并度 $\displaystyle g_n=\sum_{l=0}^{n-1}\underbrace{2}_{m_s}\cdot\underbrace{(2l+1)}_{m_l}=2n^2$

- 基态：能量 $\varepsilon_1=0$

    激发态 $\varepsilon_i$

    连续态

#### 不透明度

- 恒星大气的不透明度主要由：

    （1）束缚-束缚跃迁 $\kappa_{ik}$

    （2）束缚-自由跃迁 $\kappa_{if}$

    （3）自由-自由跃迁 $\kappa_{ff}$

    （4）散射过程等效的吸收 $\sigma_e$

    $$
    \kappa_\nu=\sum(\kappa_{ik}+\kappa_{if}+\kappa_{ff})+\sigma_e
    $$

- 爱因斯坦概率系数

    自发辐射 $A_{ki}$

    受激辐射/诱导辐射 $B_{ki}$

    受激吸收/光致电离 $B_{ik}$

    爱因斯坦关系（由热动平衡/细致平衡原理给出）
    $$
    g_kB_{ki}=g_iB_{ik}
    $$
    $$
    A_{ki}=\frac{2h\nu_{ik}^3}{c^2}B_{ik}
    $$

- 对于束缚-束缚跃迁过程：

    完全再分布假设：能级的吸收轮廓 $\varphi_\nu$ 等于发射轮廓 $\psi_\nu$

    3个概率：光致电离 $B_{ik}$ , 自发复合 $A_{ki}$ , 光致/感应复合 $B_{ki}$

    3个数目：光致跃迁 $n_i\varphi_\nu B_{ik}I_\nu$ = 自发复合 $n_k\psi_\nu A_{ki}$ + 光致复合 $n_k\psi_\nu B_{ki}I_\nu$

    细致平衡原理给出概率系数关系，谐振子计算给出吸收概率系数，最后给出发射和吸收系数 $\kappa,\eta$（感应复合当作负吸收放到吸收系数）

- 对于束缚-自由跃迁过程：

    记光致电离概率 $P_\nu$ 数目 $n_0 P_\nu I_\nu$

    自发复合概率 $G(v)$ 数目 $n_1 vG\dfrac{\mathrm{d}n_e}{\mathrm{d}v}$

    感应复合概率 $F(v)$ 数目 $n_1 vF\dfrac{\mathrm{d}n_e}{\mathrm{d}v}I_\nu$

    由细致平衡原理（电离=复合）给出 Einstein-Milne 关系
    $$
    \frac{G}{F}=\frac{2h\nu^3}{c^2}
    $$
    $$
    P_\nu=\frac{2U_1}{U_0}\frac{4\pi m^2 v^2}{h^2}F=\frac{4\pi}{h\nu}\frac{U_1}{U_0}\left(\frac{mcv}{h\nu}\right)^2G
    $$

- 对于自由-自由跃迁过程：

    记自由-自由吸收概率 $P_\nu$ 数目 $n_in_ef(\varepsilon_0)P_\nu I_\nu$

    自发辐射概率 $Q_\nu$ 数目 $n_in_ef(\varepsilon)Q_\nu$

    感应辐射概率 $R_\nu$ 数目 $n_in_ef(\varepsilon)R_\nu I_\nu$

- 对于散射过程：

    光子在自由电子上的汤姆孙散射 （低速，只变方向） $\sigma_e$

    光子在自由电子上的康普顿散射 （高速，方向频率都变） $\sigma_C$

    束缚电荷的瑞利散射 $\sigma_R$

- 平均不透明度近似：与频率无关 ${\rm d}\tau=-\rho\kappa_P{\rm d}z$

#### 原子和离子的连续吸收

- 类氢原子的吸收系数：

    束缚-自由吸收 吸收系数 $(k_\nu)_{\rm bf}\sim n^{-5}\nu^{-3}$ （$n$ 是能级主量子数）

    自由-自由吸收 吸收系数 $(k_\nu)_{\rm ff}$

- 各类光谱型恒星大气辐射的吸收：

    | 光谱型 | 主要吸收 |
    |:---|:---|
    | O 型 | 自由电子散射 |
    | O-B2 型 | 自由电子散射、中性氢 |
    | B2->更晚 B 型 | 中性氢吸收，紫外考虑金属 bf 和 ff 产生的吸收 |
    | A0 型 | 中性氢，${\rm H}_2^+$ |
    | A0->更晚型 | ${\rm H}^-$ 重要性增加 |
    | 晚 A 和 F 型 | ${\rm H}^-$ 起决定作用 |
    | F 型 | 还要考虑 ${\rm H}_2$ 分子吸收 |
    | F5-G 型 | ${\rm H}^-$ 的作用占 $60\%$，金属在紫外特别重要，氢原子光电吸收减弱，但中性氢原子等的瑞利散射在短波区不可忽略 |
    | K, M 等晚型 | 分子的分立跃迁、${\rm H}_2$ 的瑞利散射、分子的离解（红外）、尘埃包层中的尘埃吸收 |

### 物态方程

- 物态方程 $\rho=\rho(P,T,X_i)$

    总压强 $P=P_R+R_g$

- 辐射压强 $P_R$
    $$
    P_R=\frac{1}{3}u=\frac{1}{3}aT^4
    $$
    其中 $a=4\sigma_{\rm SB}/c$, $\sigma_{\rm SB}=5.67\times 10^{-5}\,{\rm erg}\,{\rm cm}^{-2}\,{\rm s}^{-1}\,{\rm K}^{-4}$

- 气体压强 $P_g$

    1. 大气由原子、离子和电子组成：
        $$
        P_g=P_\alpha+P_e=(n_\alpha+n_e)kT
        $$
    2. 大气由原子、离子和分子态氢组成：
        $$
        P_H=n_HkT=[n(H)+n(H^-)+n(H^+)+2n(H_2)+2n(H_2^+)]kT
        $$

- Local Thermodynamic Equilibrium (LTE): 低温高密

    LTE: $n_i=n_i(T,n_e)$

    NLTE: $n_i=n_i(T,n_e,J)$

- 一般形式的气体压强 $P_g=nkT$

    粒子数密度 $n=n_e+\sum_\alpha\sum_\beta\sum_i n_i^{\alpha\beta}$

    密度 $\rho=\sum_\alpha m_\alpha \sum_\beta\sum_i n_i^{\alpha\beta}$

    （$\alpha$ 粒子类型，$\beta$ 电离度，$i$ 激发态）

    求解 $n_i^{\alpha\beta}$:

    (1) LTE: Saha 公式 + 粒子数守恒 + 电荷守恒 （由局部热力学参量确定）

    (2) NLTE: 统计平衡方程 + 粒子数守恒 + 电荷守恒 （不能由局部热力学参量确定）

## 恒星大气的基本方程组

### 统计平衡方程

- 原子每个能级上的占据数为常数，不随时间变化
    $$
    \frac{\mathrm{d}}{\mathrm{d}t}n_i^{\alpha\beta}=0
    $$

- 从能级 $i$ 跃迁到 $j$ 的概率 $P_{ij}$

    与辐射场有关

    由辐射和碰撞部分组成 $P_{ij}=R_{ij}+C_{ij}$

### 粒子数守恒和电荷守恒方程

- 总粒子数守恒
    $$
    n=n_e+\sum_\alpha\sum_\beta\sum_i n_i^{\alpha\beta}
    $$
- 元素 $\alpha$ 的粒子数守恒
    $$
    n X_\alpha=\sum_\beta\sum_i n_i^{\alpha\beta}
    $$
- 电荷守恒 （恒星大气电中性）
    $$
    n_e=\sum_\alpha\sum_\beta\beta\sum_i n_i^{\alpha\beta}
    $$

### 流体静力学平衡方程

- 流体静力平衡
    $$
    \frac{\mathrm{d}P}{\mathrm{d}r}=-\rho(r)g(r)
    $$

- Barometric 公式（等温大气的密度分布）
    $$
    P=\frac{\rho kT}{m_H\mu}=\frac{\rho RT}{\mu}=N_gkT
    $$
    $$
    \Rightarrow \rho(r)=\rho(r_0){\rm e}^{-(r-r_0)/H}
    $$
    with scale height $H=\dfrac{kT}{gm_H\mu}$

### 辐射转移方程

- 辐射转移方程
    $$
    \mu\frac{\mathrm{d}I_\nu}{\mathrm{d}z}=-\kappa_\nu I_\nu+\eta_\nu
    $$
    $$
    \mu\frac{\mathrm{d}I_\nu}{\mathrm{d}\tau_\nu}=I_\nu-\eta_\nu/\kappa_\nu=I_\nu-S_\nu
    $$

- 通解：
    $$
    \frac{\mathrm{d}}{\mathrm{d}\tau_\nu}\left(I_\nu{\rm e}^{-\tau_\nu/\mu}\right)=-\frac{1}{\mu}S_\nu{\rm e}^{-\tau_\nu/\mu}
    $$
    $$
    I_\nu(0)=I_\nu(\tau_\nu){\rm e}^{-\tau_\nu/\mu}+\int_0^{\tau_\nu}S_\nu{\rm e}^{-t_\nu/\mu}\frac{\mathrm{d}t_\nu}{\mu}
    $$

### 能量平衡方程与能量定理

- 大气能量转移方式：

    辐射转移：由表面向内大约到 $\tau=1$ 的范围

    对流转移：在 $\tau=1$ 以下的区域，氢、氦部分电离区

    （OBA型 热星，$\tau=1$ 以下仍然是辐射，F及更晚型 冷星，$\tau=1$ 以下是对流）

- 能量平衡方程：
    $$
    \int_V\int_\omega \left[\kappa_\nu I_\nu(\tau_\nu,\mu)+\eta_\nu(\tau_\nu)\right]\frac{\mathrm{d}\omega}{4\pi}{\rm d}V=0
    $$

- 能量定理：
    $$
    \frac{\mathrm{d}}{\mathrm{d}z}(\pi F)=0,\quad F=\int_0^\infty F_\nu\,{\rm d}\nu
    $$
    $$
    \pi F=\pi F_{\rm rad}+\pi F_{\rm conv}=\frac{L}{4\pi R^2}=\sigma_{\rm SB}T_{\rm eff}^4
    $$

### 对流

- 对流运动的 Schwarzschild 判据：
    $$
    \frac{\mathrm{d}T}{\mathrm{d}r}=\nabla>\nabla_{\rm ad}=\left(\frac{\mathrm{d}T}{\mathrm{d}r}\right)_{\rm ad}=\frac{\gamma-1}{\gamma}\frac{T}{P}\frac{\mathrm{d}P}{\mathrm{d}r}
    $$

- 混合长理论：对流元胞在运动过程中保持自己的特性，经过一个特征长度（混合长）之后，就与当地环境完全混合了。

- 混合长理论基本方程组：

    （1）温度梯度给出辐射能流
    $$
    \pi F_{\rm rad}=\frac{4ac}{3\bar{\kappa}\rho}\frac{T^4}{H_P}\nabla_{\rm con},\quad \nabla_{\rm con}=\left(\frac{\mathrm{d}\ln T}{\mathrm{d}\ln P}\right)_{\rm con}
    $$
    （2）总能流与假定全辐射相同
    $$
    \pi F_{\rm rad}+\pi F_{\rm con}=\frac{4ac}{3\bar{\kappa}\rho}\frac{T^4}{H_P}\nabla_{\rm rad},\quad \nabla_{\rm rad}=\left(\frac{\mathrm{d}\ln T}{\mathrm{d}\ln P}\right)_{\rm rad}=\frac{3}{16\pi acG}\frac{\bar{\kappa}L_rP}{M_r T^4}
    $$
    现在有三个未知量 $F_{\rm rad},F_{\rm con},\nabla_{\rm con}$

    （3）浮力做功：一半是流体元动能 $\rho\bar{v}^2/2$ ，一半用于推开周围流体，周围流体动能 $\rho\bar{v}^2/2$
    $$
    \bar{v}^2=g\delta(\nabla_{\rm con}-\nabla_{\rm e})\frac{l^2}{8H_P}
    $$
    未知数增至五个 $F_{\rm rad},F_{\rm con},\nabla_{\rm con},\nabla_{\rm e},\bar{v}$

    （4）$\pi F_{\rm con}=\rho C_PT(g\delta)^{1/2}$ 对流传能
    $$
    \pi F_{\rm con}=\rho C_PT(g\delta)^{1/2}\frac{l^2}{4\sqrt{2}}H_P^{-3/2}(\nabla_{\rm con}-\nabla_{\rm e})^{3/2}
    $$
    （5）考虑流体元在经过 $l$ 过程由于辐射损失的能量 + 热力学第一定律
    $$
    \frac{\nabla_{\rm e}-\nabla_{\rm ad}}{\nabla_{\rm con}-\nabla_{\rm e}}=6ac\frac{T^3}{\bar{\kappa}\rho^2C_P}\frac{1}{l\bar{v}}
    $$
