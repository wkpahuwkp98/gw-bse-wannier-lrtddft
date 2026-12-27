# Bethe–Salpeter 方程与含时密度矩阵

[上一页](02-gw.md)　·　[总目录](../exciton-tddft.md#目录)　·　[下一页 · RT-TDDFT](04-rt-tddft.md)

### Bethe–Salpeter 方程

#### BSE 哈密顿量

尽管我们在 GW 过程中涉及了"电子-空穴对"型的极化率 $`P = -i GG`$，但 GW 关心的本质上仍是单个电子——极化率的作用只是改变了单个电子感受到的有效势，我们关心的也只是单个电子被屏蔽后的样子。

因此，我们需要使用 **Bethe–Salpeter 方程（BSE）** 去解电子-空穴对的薛定谔方程，才能得到电子和空穴是如何相互作用、形成束缚激子的。我们的目的很明确：得到双粒子格林函数。

为了得到双粒子格林函数，我们需要解以下方程：

```math
L(1,2;1',2') = \frac{\delta G(1,1')}{\delta U(2',2)} \qquad\text{(203)}
```

其中 $`U(2', 2)`$ 是外加势场（非局域），它代表在 $`2`$ 消灭一个粒子、在 $`2'`$ 产生一个粒子。$`\delta U`$ 代表这只是一个微扰，$`\delta G`$ 是电子传播受到的相应变化。

物理上：在 $`(2', 2)`$ 对系统施加一个微扰，那么在 $`(1, 1')`$ 的电子传播状态会发生什么变化。左侧的 $`L`$ 本质上是电子-空穴对的传播子。

> **说明：** 为什么对电子传播施加一个微扰就变成了双粒子的传播子？我们做以下推导。
>
> - 在量子力学中，系统的状态随时间演化由时间演化算符 $`S`$ 控制：
>
> ```math
> S = \exp\left( -i \int H(t) \, dt \right) \qquad\text{(204)}
> ```
>
> - 我们在哈密顿量 $`H`$ 里施加一个外场 $`U(\mathbf{r}, t)`$，它会和电子密度 $`\hat{\rho} = \hat{\psi}^\dagger \hat{\psi}`$ 耦合：
>
> ```math
> H_{\text{total}} = H_0 + \int U(\mathbf{r}, t) \, \hat{\psi}^\dagger(\mathbf{r}) \hat{\psi}(\mathbf{r}) \, d\mathbf{r} \qquad\text{(205)}
> ```
>
> - 因此，时间演化算符变为：
>
> ```math
> S[U] = \exp\left( -i \int (H_0 + U \cdot \hat{\psi}^\dagger \hat{\psi}) \, dt \right) \qquad\text{(206)}
> ```
>
> - 如果我们对 $`U`$ 求导，那么 $`U`$ 的系数（$`\hat{\psi}^\dagger \hat{\psi}`$）会出现在前面：
>
> ```math
> \frac{\delta S}{\delta U} = \left( -i \hat{\psi}^\dagger \hat{\psi} \right) \times \exp(\dots) \qquad\text{(207)}
> ```
>
> - 但我们要求 $`\frac{\delta G(1,1')}{\delta U(2',2)}`$，需要使用链式法则。在此之前，要写出格林函数包含时间演化算符 $`S`$ 的完整定义：
>
> ```math
> G(1, 1') = -i \frac{ \langle \Phi_0 | T [ S \, \hat{\psi}(1) \hat{\psi}^\dagger(1') ] | \Phi_0 \rangle }{ \langle \Phi_0 | S | \Phi_0 \rangle } \qquad\text{(208)}
> ```
>
> - 因此可以写出：
>
> ```math
> \frac{\delta G}{\delta U} = \frac{-i \langle T \, S \, \hat{\psi}(1) \hat{\psi}^\dagger(1') \hat{\psi}^\dagger(2) \hat{\psi}(2') \rangle}{\langle S \rangle} - G(1, 1') \cdot \frac{-i \langle T \, S \, \hat{\psi}^\dagger(2) \hat{\psi}(2') \rangle}{\langle S \rangle} \qquad\text{(209)}
> ```
>
> - 第一项就是双粒子格林函数 $`G_2(1, 2'; 1', 2)`$，它包含了四个场算符。
> - 第二项是单粒子格林函数乘以系统平均密度，即 $`G(1, 1') \times \langle \rho(2',2) \rangle`$。它代表了非关联部分，因为这是两个独立事件的乘积，二者没有发生任何相互作用。
> - 如果我们希望知道外场 $`U`$ 对电子传播 $`G`$ 的纯关联贡献，必须减去这个非关联部分——剩下的才是关联 $`L`$：
>
> ```math
> L(1,2;1',2') = \frac{\delta G(1,1')}{\delta U(2',2)} \qquad\text{(210)}
> ```

我们现在得到了双粒子的传播子定义，但是我们需要找到双粒子传播子的动力学方程，即 $`L`$ 满足什么动力学规律。

式（210） 是 $`L`$ 的定义式，而动力学传播要从这里出发再推导。我们前面知道，格林函数和它的逆满足：

```math
G \, G^{-1} = I \qquad\text{(211)}
```

我们对上式两边对 $`U`$ 求导，然后右乘 $`G`$ 并移项可得：

```math
\frac{\delta G}{\delta U} G^{-1} + G \frac{\delta G^{-1}}{\delta U} = 0 \quad \Longrightarrow \quad \frac{\delta G}{\delta U} = -G \left( \frac{\delta G^{-1}}{\delta U} \right) G \qquad\text{(212)}
```

它代表了：粒子先传播 $`G`$，然后受到一个微扰的变化 $`\delta G^{-1}`$，再继续传播 $`G`$ 的过程。

> **注意：** 这里我们需要计算的是扰动让 $`G`$ 改变了多少，使用现在的基准来预测扰动后 $`G`$ 的变化 $`\delta G`$。这类似于一阶微扰：
>
> ```math
> \delta \psi_n = \sum_{m \neq n} \frac{\langle m | V | n \rangle}{E_n - E_m} \psi_m \qquad\text{(213)}
> ```
>
> 我们求一阶微扰时使用的是没有微扰时候的能级。上式类似于式（138） 中的第二项，仅保留了一阶微扰。

我们现在需要得到 $`\frac{\delta G^{-1}}{\delta U}`$ 这一项。回顾式（125） Dyson 方程，$`G^{-1}`$ 包含无相互作用部分加上电子之间的 Hartree 项 $`V_H`$ 和自能项 $`\Sigma`$。引入外场 $`U`$ 后：

```math
\begin{aligned}
G^{-1} &= (i\partial_t - T - V_{ext} - U) - (V_H + \Sigma) \\
&= G_{0,U}^{-1} - (V_H + \Sigma)
\end{aligned} \qquad\text{(214)}
```

然后我们对 $`U`$ 求导：

```math
\frac{\delta G^{-1}}{\delta U} = -\frac{\delta U}{\delta U} - \frac{\delta V_H}{\delta U} - \frac{\delta \Sigma}{\delta U} \qquad\text{(215)}
```

其中 $`-\frac{\delta U}{\delta U} = -\mathbb{I}`$，而 $`V_H`$ 和 $`\Sigma`$ 都是通过 $`G`$ 间接依赖于 $`U`$ 的，因此可以写作：

```math
\begin{aligned}
\frac{\delta G^{-1}}{\delta U} &= -\mathbb{I} - \left( \frac{\delta V_H}{\delta G} \frac{\delta G}{\delta U} + \frac{\delta \Sigma}{\delta G} \frac{\delta G}{\delta U} \right) \\
&= -\mathbb{I} - \underbrace{\left( \frac{\delta V_H}{\delta G} + \frac{\delta \Sigma}{\delta G} \right)}_{K} \underbrace{\frac{\delta G}{\delta U}}_{L}
\end{aligned} \qquad\text{(216)}
```

我们把括号中前面那项定义为**相互作用核** $`K`$。重新代回式（212）：

```math
L = \frac{\delta G}{\delta U} = -G \left[ -\mathbb{I} - K \cdot L \right] G \qquad\text{(217)}
```

其中：

- 第一项 $`-G(-\mathbb{I})G = GG`$，我们把它叫做**无相互作用电子-空穴传播子** $`L_0`$。
- 第二项 $`-G(-K \cdot L)G = GGKL`$，写作 $`L_0 K L`$。

最终，双粒子传播子动力学方程为：

```math
L = L_0 + L_0 \, K \, L \qquad\text{(218)}
```

我们发现双粒子传播子方程很像单粒子 Dyson 方程（式 138），其中：

```math
L_0(1, 2; 1', 2') = G(1, 1') \times G(2', 2) \qquad\text{(219)}
```

因此式（218） 也可以做迭代展开：

```math
L = L_0 + L_0 K L_0 + L_0 K L_0 K L_0 + L_0 K L_0 K L_0 K L_0 + \cdots \qquad\text{(220)}
```

它表明：双粒子的传播是两个分别与环境有无穷次耦合的粒子传播 $`G`$，再加上二者之间无穷次相互作用 $`K`$ 的卷积。

为了把 $`K`$ 的形式写出来，我们结合它的定义：

```math
K = \frac{\delta V_{\text{tot}}}{\delta G} = \frac{\delta V_H}{\delta G} + \frac{\delta \Sigma}{\delta G} \qquad\text{(221)}
```

第一项 $`\frac{\delta V_H}{\delta G}`$ 源自 Hartree 势的变分。习惯上在 BSE 中把它称为**交换核** $`K^x`$。这里需要小心术语：这个"交换"指的是 BSE 中的两种相互作用核之一（直接 vs. 交换），来源是 Hartree 势的变分，对应虚光子在电子-空穴对中的瞬时复合-重生过程；这跟 Hartree–Fock 中源于泡利不相容原理的"交换作用"是不同的概念。

> **说明：**
>
> - 根据 Hartree 势定义：
>
> ```math
> V_H(1) = \int v(1, 2) \rho(2) \, d2 = -i \int v(1, 2) G(2, 2^+) \, d2 \qquad\text{(222)}
> ```
>
> 即在点 $`1`$ 测得的所有其他位置 $`2`$ 处的电荷 $`\rho(2)`$ 对 $`1`$ 产生的库仑力的总和。
>
> - 对其求导得到相互作用核 $`K^x`$：
>
> ```math
> K^x(1, 2; 3, 4) = \frac{\delta V_H(1)}{\delta G(3, 4)} \delta(1,2) \qquad\text{(223)}
> ```
>
> 在上式中，位置 $`1, 2`$ 已经被作为观测点，因此需要使用 $`3, 4`$ 作为扰动源来求导。这个扰动对应于在 $`3`$ 处注入一个电子、在 $`4`$ 处注入一个空穴。
>
> - 代入 Hartree 势的表达式：
>
> ```math
> \begin{aligned}
> K^x &= -i \int v(1, 2) \frac{\delta G(2, 2^+)}{\delta G(3, 4)} \, d2 \\
> &= -i \int v(1, 2) \delta(2, 3) \delta(2, 4) \, d2 \\
> &= -i \, v(1, 3) \, \delta(3, 4)
> \end{aligned} \qquad\text{(224)}
> ```
>
> - 上式包含 $`\delta(3, 4)`$，即只有当我们在同一个地方放一个电子-空穴对时才起作用。它说明：只有当我们注入的电子-空穴复合时，才会有一个非零的响应场 $`v`$ 发射出去，产生交换核作用。复合产生的能量通过 $`v`$ 扩散到位置 $`1`$。
> - **量子场论中，没有超距作用，所有的力都是通过交换粒子来实现的。** 因此可以认为这里的电子-空穴复合产生的是虚光子；$`v`$ 本质上可以认为是虚光子的传播子。"虚"是指这种光子仅参与中间过程的能量传递。因此 $`v(1, 3)`$ 描述电子-空穴对复合产生的虚光子从位置 $`3`$ 传播到位置 $`1`$。
> - 我们可以将相互作用核写作 $`K^x(1, 2; 3, 4)`$，它代表在 $`3, 4`$ 处施加扰动后，$`1, 2`$ 处的响应。这样的矩阵是一个四维张量，为了方便计算，我们把输入端合并、输出端合并，写作二维矩阵：
>
> ```math
> K_{IJ} = \begin{pmatrix} K_{11} & K_{12} & \dots \\ K_{21} & K_{22} & \dots \\ \dots & \dots & \dots \end{pmatrix} \qquad\text{(225)}
> ```
>
> 输入复合指标 $`J`$ 代表初始电子-空穴对状态 $`(v', c')`$，输出指标 $`I`$ 代表最终电子-空穴对状态 $`(v, c)`$。一个激子由一个价带空穴 $`v`$ 和一个导带电子 $`c`$ 组成。
>
> - 对其在跃迁基底下积分：
>
> ```math
> \langle vc | K | v'c' \rangle = \int d1 \, d2 \, d3 \, d4 \, \Psi^*_{vc}(1, 2) \, K(1, 2; 3, 4) \, \Psi_{v'c'}(3, 4) \qquad\text{(226)}
> ```
>
> 其中双粒子波函数 $`\Psi_{vc}(1, 2) = \phi_c(1) \phi^*_v(2)`$（空穴在 $`2`$，电子在 $`1`$）。
>
> - 因此对 $`K^x`$ 可以写成：
>
> ```math
> \langle vc | K^x | v'c' \rangle = 2 \int d\mathbf{r} \, d\mathbf{r}' \, \phi_c^*(\mathbf{r}) \phi_v(\mathbf{r}) \, v(\mathbf{r} - \mathbf{r}') \, \phi_{c'}(\mathbf{r}') \phi_{v'}^*(\mathbf{r}') \qquad\text{(227)}
> ```
>
> （前置因子 2 来源于自旋单态求和。）
>
> - 上式的形式很像跃迁偶极矩 $`\langle c | \mathbf{r} | v \rangle`$。
> - 我们将左边的 $`\phi_c^*(\mathbf{r}) \phi_v(\mathbf{r})`$ 叫做左偶极、右边的 $`\phi_{c'}(\mathbf{r}') \phi_{v'}^*(\mathbf{r}')`$ 叫做右偶极。它的物理本质不再是带电粒子之间的静电相互作用，而是两个振荡偶极子之间通过电磁场进行的能量交换。我们把这种效应叫做"天线效应"，因为它具有长程性质。
> - 这种交换作用所产生的效果是排斥效应，因为偶极振荡产生的感应极化场会阻止电子-空穴复合过程。

式（221） 的第二项 $`\frac{\delta \Sigma}{\delta G}`$ 是激子结合能的来源。根据 GW 近似，电子自能为 $`\Sigma(1, 2) = i G(1, 2) W(1, 2)`$，因此这一项可以写作：

```math
\frac{\delta \Sigma(1, 2)}{\delta G(3, 4)} = \frac{\delta [i \, G(1, 2) W(1, 2)]}{\delta G(3, 4)} \qquad\text{(228)}
```

根据求导法则 $`(uv)' = u'v + uv'`$，可以写出两项：

```math
\frac{\delta [i \, G(1, 2) W(1, 2)]}{\delta G(3, 4)} = i \frac{\delta G(1, 2)}{\delta G(3, 4)} W(1, 2) + i \, G(1, 2) \frac{\delta W(1, 2)}{\delta G(3, 4)} \qquad\text{(229)}
```

- 右边第一项根据 $`\delta`$ 函数性质为：

    $`\displaystyle \frac{\delta G(1, 2)}{\delta G(3, 4)} W(1, 2) = \delta(1, 3) \delta(2, 4) W(1, 2) \qquad\text{(230)}`$

- 右边第二项 $`\frac{\delta W}{\delta G}`$ 我们设为 0——因为 $`W`$ 取决于介电函数 $`\epsilon^{-1}`$，而 $`\epsilon^{-1}`$ 取决于极化率 $`P`$，$`P \sim GG`$；这一项描述了"激子的形成反过来改变了晶体的屏蔽性质"。在 BSE 中我们假设激子导致的扰动不会改变整个材料的介电常数。

因此第二项**直接相互作用核**为：

```math
K^d(1, 2; 3, 4) = -i \, W(1, 2) \, \delta(1, 3) \delta(2, 4) \qquad\text{(231)}
```

这一项代表电子-空穴对之间的吸引作用：因为 $`\delta(1, 3)`$ 和 $`\delta(2, 4)`$ 分别"标记"了电子和空穴的位置，$`W(1, 2)`$ 代表屏蔽后的库仑相互作用（形式如 $`\frac{1}{\epsilon r}`$）。静电势能 $`U \propto -|W|`$ 因电子-空穴异号而为负——表示吸引势，降低体系能量。这一项就是我们常说的**激子结合能**的来源。

我们写出这一项在跃迁基组下的表达：

```math
\langle vc | K^d | v'c' \rangle = -\int d\mathbf{r} \, d\mathbf{r}' \left[ \phi_c^*(\mathbf{r}) \phi_{c'}(\mathbf{r}) \right] W(\mathbf{r}, \mathbf{r}') \left[ \phi_v(\mathbf{r}') \phi_{v'}^*(\mathbf{r}') \right] \qquad\text{(232)}
```

其中 $`\phi_c^*(\mathbf{r}) \phi_{c'}(\mathbf{r})`$ 为导带电子在 $`\mathbf r`$ 处的密度重叠，$`\phi_v(\mathbf{r}') \phi_{v'}^*(\mathbf{r}')`$ 为价带电子（空穴）在 $`\mathbf r'`$ 处的密度重叠。当 $`c = c'`$ 且 $`v = v'`$ 时（对角项）最大，代表静态的电子-空穴吸引。

最后，我们写出总的相互作用核：

```math
\begin{aligned}
\langle vc | K | v'c' \rangle =& \, 2 \int d\mathbf{r} \, d\mathbf{r}' \, \phi_c^*(\mathbf{r}) \phi_v(\mathbf{r}) \, v(\mathbf{r}-\mathbf{r}') \, \phi_{c'}(\mathbf{r}') \phi_{v'}^*(\mathbf{r}') \\
&- \int d\mathbf{r} \, d\mathbf{r}' \, \phi_c^*(\mathbf{r}) \phi_{c'}(\mathbf{r}) \, W(\mathbf{r}, \mathbf{r}') \, \phi_v(\mathbf{r}') \phi_{v'}^*(\mathbf{r}')
\end{aligned} \qquad\text{(233)}
```

- 第一项**交换作用**（$`K^x`$）代表激子-激子型的远程偶极耦合，给出排斥；
- 第二项**直接作用**（$`K^d`$）代表激子内电子-空穴的屏蔽库仑吸引，给出结合能。

要写出整体的 BSE 哈密顿量，价带电子跃迁到导带还需要跨越一个准粒子带隙：

```math
H_{\text{diag}} = (\epsilon_c - \epsilon_v) \delta_{vv'} \delta_{cc'} \qquad\text{(234)}
```

因此，完整的 BSE 哈密顿量 $`H^{BSE}`$ 可以写作：

```math
H_{(vc), (v'c')}^{BSE} = \underbrace{(\epsilon_c - \epsilon_v) \delta_{vv'} \delta_{cc'}}_{\text{准粒子能隙}} + \underbrace{2 \langle vc | v | v'c' \rangle}_{\text{交换排斥}} \underbrace{- \langle cc' | W | vv' \rangle}_{\text{直接吸引}} \qquad\text{(235)}
```

#### BSE 激子波函数

我们现在有了 BSE 的哈密顿量，要解出激子能量还需要激子态的波函数。

激子态 $`|S\rangle`$ 本质是在基态 $`|0\rangle`$ 上激发一个电子-空穴对：

```math
|S\rangle = \sum_{v, c} A_{vc} \, \hat{a}_c^\dagger \hat{a}_v \, |0\rangle \qquad\text{(236)}
```

其中 $`\hat a_c^\dagger`$ 是导带轨道 $`c`$ 上的电子产生算符，$`\hat a_v`$ 是价带轨道 $`v`$ 上的电子湮灭算符（即等效地在价带中创造空穴）。

为了解出 $`A_{vc}`$，我们引入多体哈密顿量本征方程：

```math
\hat{H} |S\rangle = (E_0 + \Omega_S) |S\rangle \qquad\text{(237)}
```

其中 $`\hat{H}`$ 是二次量子化的总哈密顿量算符，$`E_0`$ 是基态能量，$`\Omega_S`$ 是激子激发能量（小于带隙），即 $`\Omega_S = E_{\text{gap}} - E_b`$（能隙减去激子结合能）。

> **说明：** 在二次量子化中，总能量算符的标准定义是把单粒子哈密顿量密度积分：
>
> ```math
> \hat{H}_0 = \int d\mathbf{r} \, \hat{\Psi}^\dagger(\mathbf{r}) \, \hat{h}(\mathbf{r}) \, \hat{\Psi}(\mathbf{r}) \qquad\text{(238)}
> ```
>
> - 代入场算符的定义式（60）（61）：
>
> ```math
> \hat{H}_0 = \int d\mathbf{r} \left[ \sum_j \phi_j^*(\mathbf{r}) \hat{a}_j^\dagger \right] \hat{h}(\mathbf{r}) \left[ \sum_i \phi_i(\mathbf{r}) \hat{a}_i \right] \qquad\text{(239)}
> ```
>
> - 把求和和算符 $`\hat a^\dagger, \hat a`$ 提到积分外（与空间坐标 $`\mathbf r`$ 无关）：
>
> ```math
> \hat{H}_0 = \sum_{j, i} \hat{a}_j^\dagger \hat{a}_i \int d\mathbf{r} \, \phi_j^*(\mathbf{r}) \, \hat{h}(\mathbf{r}) \, \phi_i(\mathbf{r}) \qquad\text{(240)}
> ```
>
> - 因为 $`\phi_i`$ 是本征态，所以 $`\hat h \phi_i = \epsilon_i \phi_i`$，代入可得：
>
> ```math
> \hat{H}_0 = \sum_i \epsilon_i \, \hat{a}_i^\dagger \hat{a}_i \qquad\text{(241)}
> ```

> **说明：** 我们一般说本征值方程，其形式为：
>
> ```math
> \mathbf{A} \mathbf x = \lambda \mathbf x \qquad\text{(242)}
> ```
>
> - 举个例子，假设算符 $`\mathbf A`$ 可以是：
>
> ```math
> \mathbf{A} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} \qquad\text{(243)}
> ```
>
> - 现在有一个向量 $`\mathbf{x} = \begin{pmatrix} 1 \\ 1 \end{pmatrix}`$，验证 $`\mathbf x`$ 是不是 $`\mathbf A`$ 的本征向量——即 $`\mathbf x`$ 在算符 $`\mathbf A`$ 的作用下保持方向不变、只被整体放大或缩小。
>
> ```math
> \mathbf{A}\mathbf{x} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} \begin{pmatrix} 1 \\ 1 \end{pmatrix} = \begin{pmatrix} 3 \\ 3 \end{pmatrix} \qquad\text{(244)}
> ```
>
> - 输出结果是原向量 $`\mathbf x`$ 的三倍，即：
>
> ```math
> \lambda \mathbf{x} = 3 \times \begin{pmatrix} 1 \\ 1 \end{pmatrix} = \begin{pmatrix} 3 \\ 3 \end{pmatrix} \qquad\text{(245)}
> ```
>
> - 因此式（242） 成立。它说明：在经过一个物理过程后，输出仅是输入的一个缩放，其方向（波函数）没有发生改变。

为了解出 $`A_{vc}`$，我们用一个探测态 $`\langle 0 | \hat{a}_{v'}^\dagger \hat{a}_{c'}`$ 左乘式（237）：

```math
\langle 0 | \hat{a}_{v'}^\dagger \hat{a}_{c'} \, \hat{H} \, |S\rangle = (E_0 + \Omega_S) \, \langle 0 | \hat{a}_{v'}^\dagger \hat{a}_{c'} \, |S\rangle \qquad\text{(246)}
```

将 $`|S\rangle`$ 的展开式代进去：

```math
\sum_{vc} \langle 0 | \hat{a}_{v'}^\dagger \hat{a}_{c'} \, \hat{H} \, \hat{a}_c^\dagger \hat{a}_v | 0\rangle A_{vc} = (E_0 + \Omega_S) \sum_{vc} \langle 0 | \hat{a}_{v'}^\dagger \hat{a}_{c'} \, \hat{a}_c^\dagger \hat{a}_v | 0\rangle A_{vc} \qquad\text{(247)}
```

其中，后面的 $`\langle 0 | \hat{a}_{v'}^\dagger \hat{a}_{c'} \, \hat{a}_c^\dagger \hat{a}_v | 0\rangle = \delta_{vv'}\delta_{cc'}`$。

并且我们在前面也推导出：

```math
K = K^x + K^d \qquad\text{(248)}
```

即相互作用核是交换核和直接核之和。BSE 哈密顿量再加入动能项（准粒子带隙）后，可写作：

```math
H_{(vc), (v'c')}^{BSE} = (\epsilon_c(\mathbf{k}) - \epsilon_v(\mathbf{k})) \delta_{vv'} \delta_{cc'} + 2 \langle cv' | v | vc' \rangle - \langle cc' | W | vv' \rangle \qquad\text{(249)}
```

第一项是"动能"（准粒子色散）项：$`\epsilon_c(\mathbf{k}) - \epsilon_v(\mathbf{k})`$ 已经是 GW 修正过的准粒子能差——既包含了 $`E_g`$（带边能差），又包含了对 $`\mathbf k`$ 的色散（动能修正）。有时为了方便简写为 $`(\epsilon_c - \epsilon_v)`$。

因此，重新代入式（247），可得：

```math
\sum_{vc} \left[ (\epsilon_c - \epsilon_v)\delta_{vv'}\delta_{cc'} + \langle v'c'|K|vc\rangle \right] A_{vc} = \Omega_S \, A_{v'c'} \qquad\text{(250)}
```

这就是 **BSE 本征方程**。

现在上面式子变成了与式（242） 一致的本征方程形式 $`H \cdot \vec{A} = \Omega \cdot \vec{A}`$。其中，左边的 $`A_{vc}`$ 是输入（所有可能的跃迁对混合在一起），右边是特定的跃迁对 $`A_{v'c'}`$。在数值计算中，调用线性代数库（如 LAPACK）找到满足上式的 $`\Omega_S`$ 和 $`A_{v'c'}`$。

接下来我们可以求出波函数的形式，写成基组展开：

```math
|\Psi^S\rangle = \sum_{v, c, \mathbf{k}} A_{vc\mathbf{k}}^S \, |v\mathbf{k} \to c\mathbf{k}\rangle \qquad\text{(251)}
```

其中 $`|v\mathbf{k} \to c\mathbf{k}\rangle`$ 是单次跃迁，代表在某个动量点 $`\mathbf k`$ 把电子从价带激发到导带；$`A_{vc\mathbf{k}}^S`$ 代表某个特定跃迁的贡献——它的平方即为该激子在 $`v\mathbf{k} \to c\mathbf{k}`$ 通道的占比；然后对所有 $`\mathbf k`$ 点和所有能带求和。

也可以把波函数写成实空间的坐标形式：

```math
\Psi^S(\mathbf{r}_e, \mathbf{r}_h) = \sum_{v, c, \mathbf{k}} A_{vc\mathbf{k}}^S \, \phi_{c\mathbf{k}}(\mathbf{r}_e) \, \phi_{v\mathbf{k}}^*(\mathbf{r}_h) \qquad\text{(252)}
```

它表明：激子在实空间的形状是由多个导带电子波函数 $`\phi_{c\mathbf{k}}(\mathbf{r}_e)`$ 和价带空穴波函数 $`\phi_{v\mathbf{k}}^*(\mathbf{r}_h)`$ 的乘积，按照 $`A_{vc\mathbf{k}}^S`$ 权重系数比例混合而成。

---

## 含时密度矩阵形式

### 场算符展开

在前面的式（71） 中，我们用场算符表达了电子密度算符。现在考虑自旋 $`\sigma`$，密度算符可以写作：

```math
\hat{\rho}(\mathbf{r}) = \sum_\sigma \hat{\psi}_\sigma^\dagger(\mathbf{r}) \, \hat{\psi}_\sigma(\mathbf{r}) \qquad\text{(253)}
```

现在我们使用正交归一的、定态 KS 轨道 $`\{\phi_{p\sigma}(\mathbf{r})\}`$ 作为基底，将场算符展开：

```math
\hat{\psi}_\sigma(\mathbf{r}) = \sum_p \phi_{p\sigma}(\mathbf{r}) \, \hat{a}_{p\sigma} \qquad\text{(254)}
```

上式是湮灭场算符，取厄米共轭得到产生场算符：

```math
\hat{\psi}_\sigma^\dagger(\mathbf{r}) = \sum_q \phi_{q\sigma}^*(\mathbf{r}) \, \hat{a}_{q\sigma}^\dagger \qquad\text{(255)}
```

其中：

- $`p, q`$ 是 KS 轨道指标，**遍历所有 KS 轨道（占据态和非占据态均包括在内）**；
- $`\hat{a}_{p\sigma}`$ 和 $`\hat{a}_{q\sigma}^\dagger`$ 分别是作用在第 $`p`$、$`q`$ 个 KS 轨道上的湮灭算符和产生算符；
- $`\phi_{q\sigma}^*(\mathbf{r})`$ 和 $`\phi_{p\sigma}(\mathbf{r})`$ 是标量函数（空间坐标确定时是确定的复数）。

我们将用 KS 轨道表达的场算符代入式（253），可得：

```math
\hat{\rho}(\mathbf{r}) = \sum_\sigma \left( \sum_q \phi_{q\sigma}^*(\mathbf{r}) \hat{a}_{q\sigma}^\dagger \right) \left( \sum_p \phi_{p\sigma}(\mathbf{r}) \hat{a}_{p\sigma} \right) \qquad\text{(256)}
```

将求和符号合并整理：

```math
\hat{\rho}(\mathbf{r}) = \sum_{p,q,\sigma} \phi_{q\sigma}^*(\mathbf{r}) \phi_{p\sigma}(\mathbf{r}) \, \hat{a}_{q\sigma}^\dagger \hat{a}_{p\sigma} \qquad\text{(257)}
```

如果要在某个量子态 $`|\Phi(t)\rangle`$ 下获得可观测电子密度 $`\rho(\mathbf{r}, t)`$，需要取期望值：

```math
\rho(\mathbf{r}, t) = \langle \Phi(t) | \hat{\rho}(\mathbf{r}) | \Phi(t) \rangle = \sum_{p,q,\sigma} \phi_{q\sigma}^*(\mathbf{r}) \phi_{p\sigma}(\mathbf{r}) \langle \Phi(t) | \hat{a}_{q\sigma}^\dagger \hat{a}_{p\sigma} | \Phi(t) \rangle \qquad\text{(258)}
```

对于左右矢而言，产生/湮灭算符会改变粒子数，因此不能提出左右矢；而两个标量函数则与态空间无关。需要注意：这里的左右矢是 Fock（粒子数占据）空间的态，并非位置表象的态：

```math
| \Phi \rangle = | n_1, n_2, n_3, \dots, n_i, \dots \rangle \qquad\text{(259)}
```

$`n_i`$ 表示第 $`i`$ 个 KS 轨道上的电子占据数（对费米子为 0 或 1）。

我们把期望值 $`\langle \Phi(t) | \hat{a}_{q\sigma}^\dagger \hat{a}_{p\sigma} | \Phi(t) \rangle`$ 定义为**单粒子约化密度矩阵**在 KS 轨道基底下的矩阵元，记作 $`P_{pq\sigma}(t)`$：

```math
P_{pq\sigma}(t) \equiv \langle \Phi(t) | \hat{a}_{q\sigma}^\dagger \hat{a}_{p\sigma} | \Phi(t) \rangle \qquad\text{(260)}
```

在上式中：

- $`\phi_{q\sigma}^*(\mathbf{r}) \phi_{p\sigma}(\mathbf{r})`$ 表达了轨道在空间中的重叠与干涉；
- $`P_{pq\sigma}(t)`$ 表示了相应轨道乘积 $`\phi_{q\sigma}^*(\mathbf{r}) \phi_{p\sigma}(\mathbf{r})`$ 在 $`t`$ 时刻的权重。

我们将空间分布属性和时间演化解耦——所有的含时演化都包含在 $`P_{pq\sigma}(t)`$ 中。最后，电子密度可以写作：

```math
\rho(\mathbf{r}, t) = \sum_{p,q,\sigma} P_{pq\sigma}(t) \, \phi_{q\sigma}^*(\mathbf{r}) \phi_{p\sigma}(\mathbf{r}) \qquad\text{(261)}
```

---

### 密度矩阵的时间演化

首先回顾一下密度矩阵。在 FSSH 的推导中曾对密度矩阵下过定义：对于双态系统 $`|\psi\rangle = c_1|1\rangle + c_2|2\rangle`$，密度矩阵的矩阵元为 $`\rho_{kj} = c_k c_j^*`$，整体的密度矩阵为：

```math
\rho = \begin{pmatrix} \rho_{11} & \rho_{12} \\ \rho_{21} & \rho_{22} \end{pmatrix} = \begin{pmatrix} |c_1|^2 & c_1 c_2^* \\ c_2 c_1^* & |c_2|^2 \end{pmatrix} \qquad\text{(262)}
```

现在我们需要一个更一般的定义。从现在开始我们做如下约定：

- $`\rho(\mathbf{r})`$ 表示空间坐标上的真实电子密度；
- $`\hat{\rho}`$ 表示密度算符；
- $`\mathbf{P}`$ 表示单粒子约化密度矩阵。

那么更一般的密度算符 $`\hat{\rho}`$ 可以写作：

```math
\hat{\rho} = \sum_i p_i \, |\Psi_i\rangle\langle\Psi_i| \qquad\text{(263)}
```

我们可以通过这个更一般的定义式推导出式（262）。

> **说明：**
>
> - 假设存在一个混合态系综：$`|\Psi\rangle`$ 以概率 $`p_A`$ 处于态 $`|\Psi_A\rangle`$，以概率 $`p_B`$ 处于态 $`|\Psi_B\rangle`$。
> - 此时密度算符可以写作：
>
> ```math
> \hat{\rho} = p_A |\Psi_A\rangle\langle\Psi_A| + p_B |\Psi_B\rangle\langle\Psi_B| = \sum_k p_k |\Psi_k\rangle\langle\Psi_k| \qquad\text{(264)}
> ```
>
> - 然后我们把每个态 $`|\Psi_k\rangle`$ 用一组正交归一的基底 $`\{|1\rangle, |2\rangle, \dots\}`$ 展开：
>
> ```math
> |\Psi_k\rangle = c_{k1} |1\rangle + c_{k2} |2\rangle = \sum_i c_{ki} |i\rangle \qquad\text{(265)}
> ```
>
> - 在量子力学中，任何一个算符 $`\hat{A}`$ 在基底 $`\{|i\rangle\}`$ 下的矩阵元定义为 $`A_{ij} = \langle i | \hat{A} | j \rangle`$，其中 $`i`$ 是行指标、$`j`$ 是列指标。因此密度算符的矩阵元可以写作：
>
> ```math
> \rho_{ij} = \langle i | \hat{\rho} | j \rangle \qquad\text{(266)}
> ```
>
> - 代入密度算符的定义式（263），可以得到：
>
> ```math
> \rho_{ij} = \sum_k p_k \langle i | \Psi_k\rangle \langle \Psi_k | j \rangle \qquad\text{(267)}
> ```
>
> - 其中 $`\langle i | \Psi_k\rangle = c_{ki}`$ 是展开系数；对 $`\langle \Psi_k | j \rangle`$ 求复共轭得到 $`c_{kj}^*`$。因此密度矩阵元为：
>
> ```math
> \rho_{ij} = \sum_k p_k \, c_{ki} \, c_{kj}^* \qquad\text{(268)}
> ```
>
> - 排成矩阵形式（以 2×2 情形为例）：
>
> ```math
> \rho = \begin{pmatrix} \rho_{11} & \rho_{12} \\ \rho_{21} & \rho_{22} \end{pmatrix} = \begin{pmatrix} \sum_k p_k \, c_{k1} c_{k1}^* & \sum_k p_k \, c_{k1} c_{k2}^* \\ \sum_k p_k \, c_{k2} c_{k1}^* & \sum_k p_k \, c_{k2} c_{k2}^* \end{pmatrix} \qquad\text{(269)}
> ```
>
> - 这是完整的混合态密度矩阵（同时包含量子叠加和经典混合）。
>
> - **纯态特例：** 如果系统是纯态，即只有单个 $`k`$（$`p_1 = 1`$、其余为 0），求和消失，演化为以下简单形式：
>
> ```math
> \rho = \begin{pmatrix} c_1 c_1^* & c_1 c_2^* \\ c_2 c_1^* & c_2 c_2^* \end{pmatrix} = \begin{pmatrix} |c_1|^2 & c_1 c_2^* \\ c_2 c_1^* & |c_2|^2 \end{pmatrix} \qquad\text{(270)}
> ```
>
> - **注意：** 退相干并不代表系统塌缩到了纯态，而只是指在密度矩阵中非对角元降低到 0。
>
> - **例子：** 假设存在一个叠加态：
>
> ```math
> |\Psi\rangle = \frac{1}{\sqrt{2}}|0\rangle + \frac{1}{\sqrt{2}}|1\rangle \qquad\text{(271)}
> ```
>
> - 根据式（270） 可以直接写出它的密度矩阵：
>
> ```math
> \rho = \begin{pmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{pmatrix} \qquad\text{(272)}
> ```
>
> - 非对角元 0.5 表明两个态之间存在显著的量子相干性。
>
> - 我们使用 $`\mathrm{Tr}(\rho^2)`$ 来检验一个态是否是纯态——纯态 $`\mathrm{Tr}(\rho^2) = 1`$，混合态 $`\mathrm{Tr}(\rho^2) < 1`$。验证当前叠加态：
>
> ```math
> \rho^2 = \begin{pmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{pmatrix} \begin{pmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{pmatrix} = \begin{pmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{pmatrix} \qquad\text{(273)}
> ```
>
> ```math
> \mathrm{Tr}(\rho^2) = 0.5 + 0.5 = 1 \qquad\text{(274)}
> ```
>
> - 退相干后，两个态之间的相干性消失（非对角元为 0），此时：
>
> ```math
> \rho_{\text{mix}} = \begin{pmatrix} 0.5 & 0 \\ 0 & 0.5 \end{pmatrix} \qquad\text{(275)}
> ```
>
> - 此时的纯度为：
>
> ```math
> \rho_{\text{mix}}^2 = \begin{pmatrix} 0.5 & 0 \\ 0 & 0.5 \end{pmatrix} \begin{pmatrix} 0.5 & 0 \\ 0 & 0.5 \end{pmatrix} = \begin{pmatrix} 0.25 & 0 \\ 0 & 0.25 \end{pmatrix} \qquad\text{(276)}
> ```
>
> ```math
> \mathrm{Tr}(\rho_{\text{mix}}^2) = 0.25 + 0.25 = 0.5 \qquad\text{(277)}
> ```
>
> - 此时已变为混合态——失去了量子相干性，只保留了"50% 概率在态 $`|0\rangle`$、50% 概率在态 $`|1\rangle`$"的经典概率。
>
> - 如果对混合态进行一次测量并测到了态 $`|0\rangle`$，那么密度矩阵塌缩为：
>
> ```math
> \rho_{\text{post}} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \qquad\text{(278)}
> ```
>
> - 再检验纯度：
>
> ```math
> \mathrm{Tr}(\rho_{\text{post}}^2) = 1 + 0 = 1 \qquad\text{(279)}
> ```
>
> - 因为观测的"投影"作用，态变成了 100% 确定在态 $`|0\rangle`$ 上的纯态。

回到含时演化推导。假设一个纯态体系的含时薛定谔方程为（原子单位制 $`\hbar = 1`$）：

```math
i \frac{\partial |\Psi(t)\rangle}{\partial t} = \hat{H} |\Psi(t)\rangle \qquad\text{(280)}
```

对应的左矢方程为：

```math
-i \frac{\partial \langle\Psi(t)|}{\partial t} = \langle\Psi(t)| \hat{H} \qquad\text{(281)}
```

前面得到了密度算符（纯态下）$`\hat{\mathbf P} = |\Psi\rangle\langle\Psi|`$。现在对其求时间导数（链式法则）：

```math
i \frac{\partial \hat{\mathbf{P}}}{\partial t} = i \left( \frac{\partial |\Psi\rangle}{\partial t} \langle\Psi| + |\Psi\rangle \frac{\partial \langle\Psi|}{\partial t} \right) \qquad\text{(282)}
```

然后代入式（280） 和 (267)：

```math
i \frac{\partial \hat{\mathbf{P}}}{\partial t} = (\hat{H} |\Psi\rangle) \langle\Psi| - |\Psi\rangle (\langle\Psi| \hat{H}) = \hat{H} (|\Psi\rangle \langle\Psi|) - (|\Psi\rangle \langle\Psi|) \hat{H} = \hat{H}\hat{\mathbf{P}} - \hat{\mathbf{P}}\hat{H} \qquad\text{(283)}
```

上式就是密度算符与哈密顿量的对易关系。引入对易子 $`[\hat{H}, \hat{\mathbf{P}}] \equiv \hat{H}\hat{\mathbf{P}} - \hat{\mathbf{P}}\hat{H}`$，因此可以写作：

```math
i \frac{\partial \mathbf{P}(t)}{\partial t} = [\mathbf{H}(t), \mathbf{P}(t)] \qquad\text{(284)}
```

这就是 **Liouville–von Neumann 方程**——它是我们之后 Casida 方程推导的出发点。
如果我们直接求解这个 LvN 方程，就是及其昂贵的实时含时密度泛函理论（Real-Time TDDFT, RT-TDDFT）。
因为这是一个及其复杂的非线性耦合偏微分方程，无法求出解析解，只能一步步在时间域进行昂贵的数值积分。
（虽然这一大章叫 Casida 方程，然而并没有出现 Casida 方程，但是我也不知道叫什么好了）

---

[上一页](02-gw.md)　·　[总目录](../exciton-tddft.md#目录)　·　[下一页 · RT-TDDFT](04-rt-tddft.md)
