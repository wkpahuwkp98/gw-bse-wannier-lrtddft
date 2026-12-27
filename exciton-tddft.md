# 激子与激发态的多体理论 —— 从二次量子化到 GW-BSE 与 TDDFT

## 分章阅读

1. [二次量子化与激子模型](exciton-tddft.md)　式（1）至（110）
2. [GW 近似与准粒子能量](chapters/02-gw.md)　式（111）至（202）
3. [Bethe–Salpeter 方程与含时密度矩阵](chapters/03-bse.md)　式（203）至（284）
4. [RT-TDDFT](chapters/04-rt-tddft.md)　式（285）至（362）
5. [LR-TDDFT、OT-SRSH 与参考文献](chapters/05-lr-tddft.md)　式（363）至（477）

[下载完整单文件原稿](https://raw.githubusercontent.com/wkpahuwkp98/gw-bse-wannier-lrtddft/558fafa190f626fbe3a8fb467932598346d47ff5/exciton-tddft.md)

## 目录

- [激子与激发态的多体理论 —— 从二次量子化到 GW-BSE 与 TDDFT](#激子与激发态的多体理论--从二次量子化到-gw-bse-与-tddft)
  - [目录](#目录)
  - [什么是激子](#什么是激子)
  - [单粒子表象](#单粒子表象)
  - [多粒子表象](#多粒子表象)
    - [一次量子化](#一次量子化)
    - [二次量子化](#二次量子化)
      - [产生与湮灭算符](#产生与湮灭算符)
        - [位置算符与动量算符](#位置算符与动量算符)
        - [一维谐振子](#一维谐振子)
        - [产生湮灭算符的性质及物理意义](#产生湮灭算符的性质及物理意义)
      - [占据数表象的矩阵表示](#占据数表象的矩阵表示)
      - [场算符](#场算符)
        - [场算符的性质及物理意义](#场算符的性质及物理意义)
  - [激子模型](#激子模型)
    - [相互作用的二次量子化](#相互作用的二次量子化)
    - [双带近似](#双带近似)
    - [双电子到电子-空穴对](#双电子到电子-空穴对)
    - [激子哈密顿量和激子态](#激子哈密顿量和激子态)
    - [Wannier 方程](#wannier-方程)
  - [GW + BSE](chapters/02-gw.md#gw--bse)
    - [GW 近似](chapters/02-gw.md#gw-近似)
      - [单粒子格林函数](chapters/02-gw.md#单粒子格林函数)
      - [Dyson 方程](chapters/02-gw.md#dyson-方程)
      - [双粒子格林函数](chapters/02-gw.md#双粒子格林函数)
      - [Hedin 方程组](chapters/02-gw.md#hedin-方程组)
        - [Schwinger 导数](chapters/02-gw.md#schwinger-导数)
        - [逆介电函数和顶点函数](chapters/02-gw.md#逆介电函数和顶点函数)
        - [库仑屏蔽和极化率](chapters/02-gw.md#库仑屏蔽和极化率)
        - [封闭循环与 G0W0](chapters/02-gw.md#封闭循环与-g0w0)
    - [Bethe–Salpeter 方程](chapters/03-bse.md#bethesalpeter-方程)
      - [BSE 哈密顿量](chapters/03-bse.md#bse-哈密顿量)
      - [BSE 激子波函数](chapters/03-bse.md#bse-激子波函数)
  - [含时密度矩阵形式](chapters/03-bse.md#含时密度矩阵形式)
    - [场算符展开](chapters/03-bse.md#场算符展开)
    - [密度矩阵的时间演化](chapters/03-bse.md#密度矩阵的时间演化)
  - [RT-TDDFT 与 LR-TDDFT](chapters/04-rt-tddft.md#rt-tddft-与-lr-tddft)
    - [RT-TDDFT](chapters/04-rt-tddft.md#rt-tddft)
      - [显式传播](chapters/04-rt-tddft.md#显式传播)
      - [半隐式传播](chapters/04-rt-tddft.md#半隐式传播)
      - [RT-TDDFT 的可观测量](chapters/04-rt-tddft.md#rt-tddft-的可观测量)
    - [LR-TDDFT](chapters/05-lr-tddft.md#lr-tddft)
      - [微扰密度矩阵演化](chapters/05-lr-tddft.md#微扰密度矩阵演化)
      - [微扰哈密顿量与 Hartree–xc 耦合核](chapters/05-lr-tddft.md#微扰哈密顿量与-hartreexc-耦合核)
      - [傅里叶变换](chapters/05-lr-tddft.md#傅里叶变换)
      - [响应理论](chapters/05-lr-tddft.md#响应理论)
      - [Casida 方程](chapters/05-lr-tddft.md#casida-方程)
      - [构建激子多体波函数基底](chapters/05-lr-tddft.md#构建激子多体波函数基底)
      - [类 FSSH 含时演化](chapters/05-lr-tddft.md#类-fssh-含时演化)
      - [多体非绝热耦合的单粒子表象](chapters/05-lr-tddft.md#多体非绝热耦合的单粒子表象)
  - [OT-SRSH 泛函（最优调控范围分离杂化泛函）](chapters/05-lr-tddft.md#ot-srsh-泛函最优调控范围分离杂化泛函)

## 什么是激子

当价带上的电子被激发到导带上时，会在价带上留下一个空穴；电子与空穴之间存在强烈的库仑相互作用，由此形成的束缚电子-空穴对被称作**激子（exciton）**。

如果电子-空穴对能够与晶格发生强相互作用，激子周围的晶格会发生畸变，这种畸变会产生一个势阱，反过来将激子捕获在某一位点上，从而形成**自陷激子态（self-trapped exciton, STE）**。

---

## 单粒子表象

由于激子是存在强烈相互作用的电子-空穴对，因此单粒子近似（平均场近似）不能描述电子与空穴之间的强相互作用。

> **说明：**
>
> - 当存在一个包含 $`N`$ 个相互作用粒子的系统时，描述它的完整波函数是 $`N`$ 个粒子坐标的函数，其复杂性随着粒子数指数增长，直接求解薛定谔方程几乎不可能。
> - 这时，可以仅考虑将每个粒子看作是在一个由其他所有粒子平均作用形成的、静态的有效势场中独立运动，这种近似被称为单粒子近似或平均场近似。
> - 因此，这种情况下，就能够将相互耦合的多体问题转化成较为简单的 $`N`$ 个单体问题（对应一个 $`N`$ 阶（$`N\times N`$）的 Slater 行列式）。
> - 但是其局限性在于，如果考虑多粒子体系的关联作用，单粒子表象就会失效，因为单粒子表象无法描述多粒子之间的关联相互作用。
> - 例如，我们关心粒子 1 和粒子 2 之间的耦合，但是在单粒子表象下，考虑粒子 1 的时候，其他所有粒子均被当作粒子 1 的平均势场；粒子 2 也是如此。因此，这种情况下无法考虑到粒子 1 和粒子 2 之间的瞬时相互作用。
> - 此外，单粒子表象无法处理粒子的产生和湮灭（比如电子-空穴对的产生），因为 Slater 行列式的阶数是保持不变的。

---

## 多粒子表象

> **说明：**
>
> - 描述激子问题需要涉及电子-空穴之间的相互作用，而单粒子近似则会把二者的相互作用忽略。在单粒子近似下，激子的激发能只能是 $`E_c - E_v`$，即价带顶和导带底之间的能量差。在这种情况下，电子和空穴之间的相互作用被完全忽略了。在一般的单粒子表象下，电子在其他电子形成的平均场中运动；如果某个电子的状态发生变化，其他电子由于单粒子表象下缺乏与之的动态关联，因此其他电子的波函数不会进行瞬时调整。
> - 因此对于需要关注的多粒子体系（例如激子或俄歇过程），需要引入多粒子表象。

但是在引入多粒子表象前，我们需要了解使用什么方法来处理多粒子表象下粒子数可变的情况。

---

### 一次量子化

一次量子化是我们最早接触的形式，例如在薛定谔方程中，单粒子哈密顿量可以表示成：

```math
h_i = \hat{T} + \hat{V} = -\frac{\hbar^2}{2m}\nabla^2 + V(\mathbf{r}) \qquad\text{(1)}
```

其中 $`\hat{T}`$ 为**动能算符**，$`\hat{V}`$ 为势能算符。

动能项中，拉普拉斯算符 $`\nabla^2`$ 描述的是波函数的曲率，弯曲得越强表明曲率越大，动量越大。

势能项 $`V(\mathbf{r})`$ 是一个势场，不论是否作用在波函数上，其他粒子导致的平均势场一直都存在。

因此，整个哈密顿量是一个待解的微分方程算符，需要整体作用在波函数上，才能得到其本征能量等性质。

此时，如果我们使用最简单的独立粒子近似（即粒子间无相互作用），那么 $`N`$ 个电子整体的哈密顿量为：

```math
H_p \approx \sum_{i=1}^N h_i \qquad\text{(2)}
```

最终得到的总能量等于每个电子能量的简单相加 $`E = \sum \epsilon_i`$。

如果考虑相互作用，此时 $`N`$ 个电子整体的哈密顿量为：

```math
H = \sum_{i=1}^N \left(-\frac{\hbar^2}{2m}\nabla_i^2 + V(\mathbf{r}_i)\right) + \frac{1}{2}\sum_{i \neq j} \frac{e^2}{|\mathbf{r}_i - \mathbf{r}_j|} \qquad\text{(3)}
```

其中最后一项为多体算符，表示第 $`i`$ 个电子和第 $`j`$ 个电子之间的相互作用。

虽然第一量子化能够写出最后一项的电子-电子相互作用项，但是很难求解，因为第 $`i`$ 个电子和第 $`j`$ 个电子的坐标在分母中，在 $`N`$ 个电子的情况下需要求解一个 $`3N`$ 维的偏微分方程。

如果考虑单电子（平均场）近似，那么这一项可以写作：

```math
V_{ee} = \sum_{i\lt j} \frac{e^2}{r_{ij}} \qquad\text{(4)}
```

在 DFT 中，对应的能量通常包含三部分：

```math
\left\langle \sum_{i\lt j} \frac{e^2}{r_{ij}} \right\rangle = E_{\text{Hartree}} + E_{\text{Exchange}} + E_{\text{Correlation}} \qquad\text{(5)}
```

第一项被称为 Hartree 项，包含了经典的静电排斥相互作用。后两项为交换-关联项。其中，**交换项**来源于泡利不相容原理：相同自旋的电子会因 Pauli 排斥而相互回避（"Pauli 空穴"），从而降低体系能量。**关联项**来源于不同自旋电子之间的瞬时库仑回避（"Coulomb 空穴"），它会让一个电子周围出现另一个电子的概率降低，进一步降低整体能量。

交换项和关联项均会导致额外的能量下降。其中，由于 Hartree–Fock 方法显式构造了 Slater 行列式，因此其计算的交换作用是精确的；主要难以准确描述的是关联项。

上述为一次量子化。由于需要构造巨大的 Slater 行列式，且无法处理粒子数变化的情况，因此需要进行二次量子化来处理这种情况。

---

### 二次量子化

在进入二次量子化之前，我们需要引入一些工具来描述二次量子化。

#### 产生与湮灭算符

由于我们需要研究激子，而激子不是不变的——它们可以通过吸收光子而产生，也能通过辐射（发光）或非辐射（声子）过程湮灭。产生和湮灭算符可以很好地描述这种动态的粒子数变化情况。

##### 位置算符与动量算符

在二次量子化的框架下，产生与湮灭算符并不是基础的算符，而是由位置算符和动量算符派生出来的。因此我们先来看位置算符和动量算符是怎么得来的。（以下过程可能和格里菲斯量子力学讲义中略有不同）

对于一个处于 $`x`$ 位置的**粒子**，其位置期望值应该是：

```math
\langle x \rangle = \int_{-\infty}^{\infty} x \, |\Psi(x, t)|^2 \, dx = \int_{-\infty}^{\infty} \Psi^*(x, t) \, \hat{x} \, \Psi(x, t) \, dx = \langle \Psi | \hat{x} | \Psi \rangle \qquad\text{(6)}
```

我们可以看出，一个"算符"是对其后函数做某种操作的指令。位置算符告诉你乘以 $`x`$，作用在波函数上，就能得到波函数的位置期望值。因此，我们将位置算符定义为 $`\hat{x}`$。

同样地，我们可能对粒子的运动速度感兴趣，对 $`\langle x \rangle`$ 关于时间 $`t`$ 求导可得：

```math
\frac{d\langle x \rangle}{dt} = \int x \frac{\partial}{\partial t} |\Psi|^2 dx = \int \left( \frac{\partial \Psi^*}{\partial t} x \Psi + \Psi^* x \frac{\partial \Psi}{\partial t} \right) dx \qquad\text{(7)}
```

> **注意：** 这里没有对 $`x`$ 求 $`dt`$ 是因为 $`x`$ 的积分上下限是负无穷到正无穷，$`x`$ 为积分变量而与 $`t`$ 无关，即 $`\frac{\partial x}{\partial t} = 0`$，因此求导仅对波函数求导。

使用含时薛定谔方程替换 $`\frac{\partial \Psi}{\partial t}`$，可以得到：

```math
i\hbar \frac{\partial \Psi}{\partial t} = -\frac{\hbar^2}{2m} \frac{\partial^2 \Psi}{\partial x^2} + V\Psi \qquad\text{(8)}
```

仅在左侧保留 $`\frac{\partial \Psi}{\partial t}`$ 可得：

```math
\frac{\partial \Psi}{\partial t} = \frac{1}{i\hbar} \left( -\frac{\hbar^2}{2m} \frac{\partial^2 \Psi}{\partial x^2} + V\Psi \right) \qquad\text{(9)}
```

其复共轭可以写作：

```math
\frac{\partial \Psi^*}{\partial t} = -\frac{1}{i\hbar} \left( -\frac{\hbar^2}{2m} \frac{\partial^2 \Psi^*}{\partial x^2} + V\Psi^* \right) \qquad\text{(10)}
```

将式（9） 和式（10） 代入式 (7')，可以消去势能项，仅保留动能项：

```math
\frac{d\langle x \rangle}{dt} = -\frac{1}{i\hbar} \frac{\hbar^2}{2m} \int \left( -\frac{\partial^2 \Psi^*}{\partial x^2} x \Psi + \Psi^* x \frac{\partial^2 \Psi}{\partial x^2} \right) dx \qquad\text{(11)}
```

提取其中公因子 $`-\frac{i\hbar}{2m}`$：

```math
\frac{d\langle x \rangle}{dt} = -\frac{i\hbar}{2m} \int \left( \frac{\partial^2 \Psi^*}{\partial x^2} x \Psi - \Psi^* x \frac{\partial^2 \Psi}{\partial x^2} \right) dx \qquad\text{(12)}
```

对其中 $`\int \frac{\partial^2 \Psi^*}{\partial x^2} x \Psi \, dx`$ 进行分部积分计算，就可以得到：

```math
\frac{d\langle x \rangle}{dt} = -\frac{i\hbar}{m} \int \Psi^* \frac{\partial \Psi}{\partial x} dx \qquad\text{(13)}
```

一般我们使用动量来描述粒子的速度，我们将其转化为动量：

```math
\langle p \rangle = m \frac{d\langle x \rangle}{dt} = -i\hbar \int \left( \Psi^* \frac{\partial \Psi}{\partial x} \right) dx \qquad\text{(14)}
```

上式又能写成：

```math
\langle p \rangle = \int_{-\infty}^{\infty} \Psi^*(x, t) \left( -i\hbar \frac{\partial}{\partial x} \right) \Psi(x, t) \, dx = \langle \Psi | \left( -i\hbar \frac{\partial}{\partial x} \right) | \Psi \rangle \qquad\text{(15)}
```

可以看出，括号内就是描述粒子动量的算符。它的意思是：对 $`x`$ 求导并将结果乘以 $`-i\hbar`$，作用在波函数上，就能得到波函数的动量期望值。因此，我们将动量算符定义为：

```math
\hat{p} = -i\hbar \frac{\partial}{\partial x}
```

我们对位置算符和动量算符还有一个重要的推广，即二者的对易关系为 $`[\hat{x}, \hat{p}_x] = i\hbar`$，其中：

```math
[\hat{x}, \hat{p}_x] \Psi = (\hat{x}\hat{p}_x - \hat{p}_x\hat{x}) \Psi \qquad\text{(16)}
```

分别计算两项：

```math
\begin{aligned}
(\hat{x}\hat{p}_x - \hat{p}_x\hat{x}) \Psi &= \left( -i\hbar \, x \frac{\partial \Psi}{\partial x} \right) - \left( -i\hbar \Psi - i\hbar \, x \frac{\partial \Psi}{\partial x} \right) \\
&= i\hbar \Psi
\end{aligned} \qquad\text{(17)}
```

至此，我们完成了对位置算符和动量算符的推导。接下来我们需要在此基础上推导产生和湮灭算符，而其起源则是一维谐振子。

##### 一维谐振子

对于一个一维谐振子（例如弹簧上的小球）来说，它的经典能量是动能和势能之和（在经典力学中，哈密顿量为动能和势能的总和）：

```math
H = \frac{p^2}{2m} + \frac{1}{2}m\omega^2 x^2 \qquad\text{(18)}
```

其中，$`p`$ 为粒子动量，$`m`$ 为粒子质量，$`x`$ 为粒子位置，$`\omega`$ 为角频率。

在一次量子化中，我们把 $`p`$ 和 $`x`$ 变成算符 $`\hat{p}`$ 和 $`\hat{x}`$，满足 $`[\hat{x}, \hat{p}] = i\hbar`$。此时哈密顿算符可以写作：

```math
\hat{H} = \frac{\hat{p}^2}{2m} + \frac{1}{2}m\omega^2 \hat{x}^2 \qquad\text{(19)}
```

我们求解的思路是将哈密顿算符分解。如果是普通代数量 $`u`$ 和 $`v`$，比较容易看出 $`u^2 + v^2 = (u - iv)(u + iv)`$，但是由于 $`\hat{p}`$ 和 $`\hat{x}`$ 是算符，因此不能随意交换顺序。我们先引入约化后的过渡算符，去掉常数的干扰：

```math
\hat{X} = \sqrt{\frac{m\omega}{\hbar}} \, \hat{x}, \quad \hat{P} = \frac{1}{\sqrt{m\hbar\omega}} \, \hat{p} \qquad\text{(20)}
```

此时哈密顿量可以写成更简洁的形式：

```math
\hat{H} = \frac{\hbar\omega}{2} (\hat{P}^2 + \hat{X}^2) \qquad\text{(21)}
```

这时，我们可以借用平方和分解的思想，将 $`u^2 + v^2`$ 分解为 $`(u - iv)(u + iv)`$。表现在算符上可以写作：

```math
\hat{a}_- = \frac{1}{\sqrt{2}}(\hat{X} + i\hat{P}) = \sqrt{\frac{m\omega}{2\hbar}} \left( \hat{x} + \frac{i}{m\omega} \hat{p} \right) \qquad\text{(22)}
```

```math
\hat{a}_+ = \frac{1}{\sqrt{2}}(\hat{X} - i\hat{P}) = \sqrt{\frac{m\omega}{2\hbar}} \left( \hat{x} - \frac{i}{m\omega} \hat{p} \right) \qquad\text{(23)}
```

> **注意：**
>
> - 我们将两个算符定义为 $`(\hat{X} + i\hat{P})`$ 和 $`(\hat{X} - i\hat{P})`$。
> - 这二者是不能交换顺序的，不能写作 $`(\hat{P} + i\hat{X})`$，因为它们依然是非对易的。
> - 证明如下：
> - 考虑一个连在弹簧上的小球（质量 $`m`$，频率为 $`\omega`$）。
> - 根据牛顿定律：$`F = ma \implies -kx = m \ddot{x}`$。我们更喜欢用频率代替 $`k`$，即 $`k = m\omega^2`$。
> - 因此上式可以写作：$`\ddot{x} + \omega^2 x = 0`$。
> - 这个方程的通解是正弦或者余弦函数，粒子的位置随时间变化的解为：$`x(t) = A \cos(\omega t)`$。
> - 此处的 $`A`$ 为振幅。
> - 而动量则为 $`p = mv = m\dot{x}`$，需要对时间求导，即：
>
> ```math
> \dot{x}(t) = \frac{d}{dt} [A \cos(\omega t)] = -A\omega \sin(\omega t) \qquad\text{(24)}
> ```
>
> - 因此，动量表示为：
>
> ```math
> p(t) = m \cdot (-A\omega \sin(\omega t)) = -m\omega A \sin(\omega t) \qquad\text{(25)}
> ```
>
> - 如果我们将位置和动量画在同一个坐标系中，横轴是位置，纵轴是动量，我们可以得到：
>
> ```math
> \frac{x(t)}{A} = \cos(\omega t) \qquad\text{(26)}
> ```
>
> ```math
> \frac{p(t)}{-m\omega A} = \sin(\omega t) \qquad\text{(27)}
> ```
>
> - 它们的平方和为 1，即：
>
> ```math
> \left( \frac{x}{A} \right)^2 + \left( \frac{p}{m\omega A} \right)^2 = 1 \qquad\text{(28)}
> ```
>
> - 它代表了：在 $`x`$-$`p`$ 相平面上，速度最大的时候位置在 0 点；位置最大（$`A`$）的时候速度为 0。
> - 如果我们使用欧拉公式描述，即 $`e^{-i\omega t} = \cos(\omega t) - i\sin(\omega t)`$，那么实部对应位置，虚部对应动量，组合即 $`\hat{X} + i\hat{P}`$。它代表了：在复平面上，位置和动量有 90° 的相位差，即动量和位置是不同步的。
> - 如果我们将算符写成 $`\hat{P} + i\hat{X}`$（这里先借用一个性质：湮灭算符作用在基态上必须等于 0，即 $`\hat{a} |0\rangle = 0`$），那么作用在波函数上，我们就得到 $`\left( -i\frac{d}{dX} + iX \right)\psi = 0`$，对应的波函数为 $`\psi \sim e^{+X^2/2}`$，这是一个发散的函数，归一化积分为无穷大，物理上不存在。因此，我们定义的算符顺序必须是 $`(\hat{X} + i\hat{P})`$ 和 $`(\hat{X} - i\hat{P})`$。

##### 产生湮灭算符的性质及物理意义

其中，式（22） 定义为湮灭算符 $`\hat{a}_-`$，式（23） 定义为产生算符 $`\hat{a}_+`$。

接下来我们考虑它们的对易子 $`[\hat{a}_-, \hat{a}_+]`$：

```math
[\hat{a}_-, \hat{a}_+] = C^2 \left[ \left( \hat{x} + \frac{i}{m\omega}\hat{p} \right), \left( \hat{x} - \frac{i}{m\omega}\hat{p} \right) \right] \qquad\text{(29)}
```

其中，为简化计算令 $`C = \sqrt{\frac{m\omega}{2\hbar}}`$。

对方括号中每一项求对易，可得：

```math
[\hat{a}_-, \hat{a}_+] = C^2 \Big( [\hat{x}, \hat{x}] + \left[\hat{x}, -\frac{i}{m\omega}\hat{p}\right] + \left[\frac{i}{m\omega}\hat{p}, \hat{x}\right] + \left[\frac{i}{m\omega}\hat{p}, -\frac{i}{m\omega}\hat{p}\right] \Big) \qquad\text{(30)}
```

根据算符关系，算符与自身对易，即 $`[\hat{x}, \hat{x}] = 0`$，因此第一项和第四项为 0。第二项 $`-\frac{i}{m\omega}[\hat{x}, \hat{p}]`$ 由对易关系 $`[\hat{x},\hat{p}]=i\hbar`$ 得到 $`\frac{\hbar}{m\omega}`$，同理第三项也为 $`\frac{\hbar}{m\omega}`$。

因此，最终可以得到：

```math
[\hat{a}_-, \hat{a}_+] = \left( \frac{m\omega}{2\hbar} \right) \cdot \left( \frac{2\hbar}{m\omega} \right) = 1 \qquad\text{(31)}
```

因此，式（21） 的哈密顿量最终可以分解成：

```math
\hat{H} = \hbar\omega \left( \hat{a}_+ \hat{a}_- + \frac{1}{2} \right) \qquad\text{(32)}
```

注意到由于算符的次序问题，导致后面是 $`+\frac{1}{2}`$。利用式（31） 的对易关系 $`[\hat{a}_-, \hat{a}_+] = 1`$，更一般的情况可以写作：

```math
\hat{H} = \hbar\omega \left( \hat{a}_{\mp} \hat{a}_{\pm} \mp \frac{1}{2} \right) \qquad\text{(33)}
```

或者：

```math
\hat{H} = \frac{\hbar\omega}{2} (\hat{a}_+ \hat{a}_- + \hat{a}_- \hat{a}_+) \qquad\text{(34)}
```

式（33） 和式（34） 是等价的。

下面我们说明为什么式（22） 被叫做湮灭算符、式（23） 被叫做产生算符。

从薛定谔方程 $`\hat H \psi = E \psi`$ 出发，如果将上升算符 $`\hat{a}_+`$ 作用在波函数上：

```math
\hat{H} (\hat{a}_+ \psi) = \hat{a}_+ \hat{H} \psi + [\hat{H}, \hat{a}_+] \psi \qquad\text{(35)}
```

其中对易关系为 $`[\hat{H}, \hat{a}_+] = \hbar\omega \, \hat{a}_+`$，则：

```math
\hat{H} (\hat{a}_+ \psi) = (E + \hbar\omega)(\hat{a}_+ \psi) \qquad\text{(36)}
```

这说明，$`\hat{a}_+`$ 作用在波函数上后，新的波函数依然是 $`\hat{H}`$ 的本征态，本征能量为 $`E + \hbar\omega`$。这意味着，我们可以使用上升/下降算符（产生/湮灭算符）直接生成解。

然而如果对基态 $`\psi_0`$（能量 $`\frac{1}{2}\hbar\omega`$）作用湮灭算符：$`\hat{a}_- \psi_0 = 0`$，它代表波函数消失。这保证谐振子存在一个最低能量（基态）。

> **注意：** 我们用 $`\hat{x}, \hat{p}`$ 表示出了产生湮灭算符，反过来也可以用产生湮灭算符表示位置算符和动量算符：
>
> ```math
> \hat{x} = \sqrt{\frac{\hbar}{2m\omega}} (\hat{a}_+ + \hat{a}_-) \qquad\text{(37)}
> ```
>
> ```math
> \hat{p} = i\sqrt{\frac{m\hbar\omega}{2}} (\hat{a}_+ - \hat{a}_-) \qquad\text{(38)}
> ```
>
> 这时，$`\hat{x}`$ 代表着：测量粒子位置时，对粒子数状态进行了扰动，系统同时处于"少一个粒子"和"多一个粒子"的叠加态。同理动量算符也是如此。将位置算符作用在有 $`n`$ 个粒子的 $`|n\rangle`$ 态上：
>
> ```math
> \begin{aligned}
> \hat{x} |n\rangle &\propto (\hat{a}_- + \hat{a}_+) |n\rangle \\
> &= \hat{a}_- |n\rangle + \hat{a}_+ |n\rangle \\
> &= \sqrt{n} |n-1\rangle + \sqrt{n+1} |n+1\rangle
> \end{aligned} \qquad\text{(39)}
> ```
>
> 可以看到，位置算符作用在 $`|n\rangle`$ 态后，系统处在 $`|n-1\rangle`$ 和 $`|n+1\rangle`$ 的叠加态。

> **注意：**
>
> - 产生算符 $`\hat{c}^\dagger`$ 和湮灭算符 $`\hat{c}`$ 互为厄米共轭。（在二次量子化中，我们使用厄米共轭符号 $`\dagger`$ 表示产生算符，不加 $`\dagger`$ 的代表湮灭算符，作为一般的记号规则。）
> - 湮灭算符我们使用之前的无量纲化形式：
>
> ```math
> \hat{c} = C \left( \hat{x} + \frac{i}{m\omega} \hat{p} \right) \qquad\text{(40)}
> ```
>
> - 其中 $`C = \sqrt{\frac{m\omega}{2\hbar}}`$。
> - 对其取厄米共轭 $`\dagger`$：
>
> ```math
> \hat{c}^\dagger = \left[ C \left( \hat{x} + \frac{i}{m\omega} \hat{p} \right) \right]^\dagger \qquad\text{(41)}
> ```
>
> - 其中实数 $`C`$ 保持不变，即 $`C^*=C`$。又因为力学量算符均为厄米算符，故 $`\hat{x}^\dagger = \hat{x}`$、$`\hat{p}^\dagger = \hat{p}`$，中间仅 $`i`$ 变号，整理得：
>
> ```math
> \hat{c}^\dagger = C \left( \hat{x} - \frac{i}{m\omega} \hat{p} \right) \qquad\text{(42)}
> ```
>
> - 我们就得到了产生算符，证毕。
> - 因此，我们在后续约定使用 $`\hat{c}^\dagger`$ 代表产生算符，$`\hat{c}`$ 代表湮灭算符。

#### 占据数表象的矩阵表示

我们考虑一个包含三个态的系统，把它写作列向量：第一行定义为真空态，第二行定义为态 1，第三行定义为态 2，并作如下约定：

```math
|vac\rangle = \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} \qquad\text{(43)}
```

它代表 100% 概率是空的，0% 在轨道（态）1，0% 在轨道（态）2。

```math
|1\rangle = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} \qquad\text{(44)}
```

它代表电子 100% 在第一个轨道（态）里。

```math
|2\rangle = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} \qquad\text{(45)}
```

它代表电子 100% 在第二个轨道（态）里。

产生算符的含义是将真空态变为某个态中有电子的情况。以态 1 为例，要把 $`\begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}`$ 变成 $`\begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix}`$，那么态 1 的产生算符应该写作：

```math
\hat{c}_1^\dagger = \begin{pmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix} \qquad\text{(46)}
```

将这个算符作用在真空态：

```math
\begin{pmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix} \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix} = \begin{pmatrix} 0 \\ 1 \\ 0 \end{pmatrix} \qquad\text{(47)}
```

这时电子就产生在态 1 上。同理，态 2 的产生算符和湮灭算符也是如此，这里不再赘述。

如果要将电子从态 1 跳跃到态 2，我们可以写作：

```math
\hat{t}_{1\to2} = \hat{c}_2^\dagger \hat{c}_1 \qquad\text{(48)}
```

因为算符的作用顺序是从右向左：首先湮灭算符作用在态 1 消灭电子，随后产生算符在态 2 产生电子，它们整体可以写作跳跃算符 $`\hat{t}_{1\to2}`$。

#### 场算符

前面我们推导得到的哈密顿量（即式 34）是从非相互作用的谐振子得到的，也就是最理想的情况。然而实际更复杂的量子场是由无数个耦合在一起的谐振子组成的，我们并不清楚实际的产生湮灭算符是什么样子的。

现在，我们需要从一次量子化的形式转换为二次量子化。

在一次量子化中，希尔伯特空间内任意一个量子态 $`|\psi\rangle`$ 都可以用一组完备的基底 $`\{|n\rangle\}`$ 展开：

```math
|\psi\rangle = \sum_n C_n |n\rangle \qquad\text{(49)}
```

其中 $`C_n`$ 是投影系数。

> **注意：**
>
> - 如果我们使用哈密顿量作用在态 $`|\Psi\rangle`$ 上，得到的本征方程为：
>
> ```math
> \hat{H} |\Psi\rangle = E |\Psi\rangle \qquad\text{(50)}
> ```
>
> - 它代表了哈密顿算符 $`\hat{H}`$ 作用在波函数 $`|\Psi\rangle`$ 上，得到了一个能量值 $`E`$。表明 $`|\Psi\rangle`$ 是一个能量定态：使用哈密顿算符测量能量，会得到一个 100% 的确定值 $`E`$，且测量后系统状态不变。上式为能量的本征方程。
> - 类似地，如果有一个位置算符 $`\hat{\vec{r}}`$ 作用在状态 $`|\Psi\rangle`$ 上，得到的本征方程为：
>
> ```math
> \hat{\vec{r}} |\Psi\rangle = \vec{R} |\Psi\rangle \qquad\text{(51)}
> ```
>
> - 它表明 $`|\Psi\rangle`$ 是一个位置定态。如果测量位置，那么粒子 100% 处于位置 $`\vec{R}`$ 处。上式为位置的本征方程。
> - **重要：** 根据波函数的定义——处于状态 $`|n\rangle`$ 的粒子在位置 $`\vec{r}`$ 被发现的概率幅——可以将波函数 $`\phi_n(\vec{r})`$ 写作：
>
> ```math
> \phi_n(\vec{r}) = \langle \vec{r} | n\rangle \qquad\text{(52)}
> ```
>
> - 其中，只要 $`\{|n\rangle\}`$ 是完备的，就具备以下性质：
>
> ```math
> \sum_n |n\rangle \langle n| = \hat{1} \qquad\text{(53)}
> ```
>
> - 这个算符为单位算符，可以将任何态投影上去且不丢失任何信息。上式叫做**完备性关系**。

现在我们需要了解位置态。使用 $`\{|n\rangle\}`$ 将 $`|\vec{r}\rangle`$ 展开：

```math
|\vec{r}\rangle = \sum_n |n\rangle \langle n | \vec{r}\rangle \qquad\text{(54)}
```

其中，$`\langle n | \vec{r}\rangle`$ 是位置态在 $`|n\rangle`$ 基底下的展开系数。由波函数的定义 $`\phi_n(\vec{r}) = \langle \vec{r} | n\rangle`$，对它求复共轭可得：

```math
\langle n | \vec{r}\rangle = \langle \vec{r} | n\rangle^* = \phi_n^*(\vec{r}) \qquad\text{(55)}
```

因此位置态 $`|\vec{r}\rangle`$ 可以用能级态 $`|n\rangle`$ 表示：

```math
|\vec{r}\rangle = \sum_n \phi_n^*(\vec{r}) |n\rangle \qquad\text{(56)}
```

在二次量子化中，每个态都对应一个产生算符。根据之前的推导，产生算符 $`\hat{c}_n^\dagger`$ 作用在真空上，会创造出状态 $`|n\rangle`$：

```math
|n\rangle = \hat{c}_n^\dagger |0\rangle \qquad\text{(57)}
```

同样地，如果有一个产生算符 $`\hat{\psi}^\dagger(\vec{r})`$，作用在真空上，能够创造出位置在 $`\vec{r}`$ 的粒子：

```math
|\vec{r}\rangle = \hat{\psi}^\dagger(\vec{r}) |0\rangle \qquad\text{(58)}
```

我们将式（57） 和 (57) 代入式（56），就可以得到：

```math
\hat{\psi}^\dagger(\vec{r}) |0\rangle = \left( \sum_n \phi_n^*(\vec{r}) \hat{c}_n^\dagger \right) |0\rangle \qquad\text{(59)}
```

由于两个算符作用在真空态上得到相同的态，因此我们可以将两边的真空态去掉，就得到了：

```math
\hat{\psi}^\dagger(\vec{r}) = \sum_n \phi_n^*(\vec{r}) \hat{c}_n^\dagger \qquad\text{(60)}
```

上面这个算符我们将其定义为**场产生算符**。根据之前的推导，产生算符和湮灭算符互为厄米共轭，因此将上式整体取厄米共轭就能得到**场湮灭算符**：

```math
\hat{\psi}(\vec{r}) = \sum_n \phi_n(\vec{r}) \hat{c}_n \qquad\text{(61)}
```

场产生算符的物理意义是：在位置 $`\vec{r}`$ 处创造一个以 $`\hat{c}_n^\dagger`$ 为基底、贡献为 $`\phi_n^*(\vec{r})`$ 的粒子。同理，场湮灭算符则是消灭这样的粒子。

> **注意：**
>
> - 在式（60） 中，不要将左边的 $`\hat{\psi}^\dagger(\vec{r})`$ 跟波函数 $`\psi`$ 搞混，它是一个算符，是用波函数作为系数展开的。
> - 右边的 $`\hat{c}_n^\dagger`$ 物理含义是在第 $`n`$ 个量子态（轨道）里制造一个粒子。
> - $`\phi_n^*(\vec{r})`$ 代表了第 $`n`$ 个轨道在 $`\vec{r}`$ 处的权重，即 $`\langle n | \vec{r}\rangle`$。
> - 例如，在 $`r = 0`$ 处制造一个粒子，而现在有两个波：
>     - 波 1（$`\hat{c}_1^\dagger`$）：$`\cos(x)`$，在 $`x=0`$ 处值为 1。
>     - 波 2（$`\hat{c}_2^\dagger`$）：$`\sin(x)`$，在 $`x=0`$ 处值为 0。
> - 我们使用场产生算符：$`\hat{\psi}^\dagger(0) = \sum_n \phi_n^*(0) \hat{c}_n^\dagger`$
>     - 波 1：$`\phi_1^*(0) = \cos(0) = 1`$
>     - 波 2：$`\phi_2^*(0) = \sin(0) = 0`$
> - 最后：$`\hat{\psi}^\dagger(0) = 1 \cdot \hat{c}_1^\dagger + 0 \cdot \hat{c}_2^\dagger`$
> - 它代表了：如果要在 $`r = 0`$ 处创造一个粒子，余弦波占比是 1，而正弦波则不贡献。

##### 场算符的性质及物理意义

**1. 反对易关系**

场算符（费米子）满足如下反对易关系（$`\{A, B\} \equiv AB + BA`$）：

```math
\{ \hat{\psi}(\vec{r}), \hat{\psi}^\dagger(\vec{r}') \} = \delta(\vec{r} - \vec{r}') \qquad\text{(62)}
```

它说明了：在同一个位置发生产生湮灭操作会"撞上"（出现 $`\delta`$ 函数贡献），如果位置不同则互不影响。

```math
\{ \hat{\psi}(\vec{r}), \hat{\psi}(\vec{r}') \} = 0 \qquad\text{(63)}
```

两个湮灭算符**反对易**——即 $`\hat{\psi}(\vec{r})\hat{\psi}(\vec{r}') = -\hat{\psi}(\vec{r}')\hat{\psi}(\vec{r})`$。它体现了费米子波函数对粒子交换的反对称性：交换两次湮灭操作的次序会带来一个负号，但物理观测量（密度、能量等）不变。

```math
\{ \hat{\psi}^\dagger(\vec{r}), \hat{\psi}^\dagger(\vec{r}') \} = 0 \qquad\text{(64)}
```

两个产生算符也满足反对易关系。特别地，取 $`\vec r=\vec r'`$ 可得 $`[\hat\psi^\dagger(\vec r)]^2 = 0`$，即不能在同一个位置产生两个相同自旋的电子——这正是**泡利不相容原理**的体现。

以下我们做式（62） 的推导：

```math
\{ \hat{\psi}(\vec{r}), \hat{\psi}^\dagger(\vec{r}') \} = \left\{ \sum_n \phi_n(\vec{r}) \hat{c}_n, \, \sum_m \phi_m^*(\vec{r}') \hat{c}_m^\dagger \right\} \qquad\text{(65)}
```

我们将求和符号提出：

```math
= \sum_{n,m} \phi_n(\vec{r}) \phi_m^*(\vec{r}') \{ \hat{c}_n, \hat{c}_m^\dagger \} \qquad\text{(66)}
```

其中我们有以下基本反对易关系（公理）：

```math
\{ \hat{c}_n, \hat{c}_m^\dagger \} = \delta_{nm} \qquad\text{(67)}
```

```math
\{ \hat{c}_n, \hat{c}_m \} = 0 \qquad\text{(68)}
```

因此，式（66） 末尾的反对易子变为 $`\delta_{nm}`$，消掉一个求和符号：

```math
\{ \hat{\psi}(\vec{r}), \hat{\psi}^\dagger(\vec{r}') \} = \sum_n \phi_n(\vec{r}) \phi_n^*(\vec{r}') \qquad\text{(69)}
```

由于基底 $`\{|n\rangle\}`$ 是完备的，因此：

```math
\sum_n \phi_n(\vec{r}) \phi_n^*(\vec{r}') = \delta(\vec{r} - \vec{r}') \qquad\text{(70)}
```

证毕。

**2. 电子密度算符**

我们在 DFT 中关心的电子密度，在一次量子化中可以写成 $`\rho = |\psi|^2 = \psi^* \psi`$。那么在二次量子化中，可以将其表示为：

```math
\hat{n}(\vec{r}) = \hat{\psi}^\dagger(\vec{r}) \hat{\psi}(\vec{r}) \qquad\text{(71)}
```

上式被称为**（局域）密度算符**或粒子数密度算符，其物理意义是 $`\vec{r}`$ 处的电子密度，与一次量子化相比只是变成了算符形式。

上式较为重要，且其产生湮灭算符顺序不能更换。对于费米子，由于泡利不相容原理，在位置 $`\vec{r}`$ 处（给定自旋下）只能存在一个粒子，因此使用粒子数算符只能得到两个结果：

- 原本在 $`\vec{r}`$ 处的态是 $`|0\rangle`$（没有粒子），湮灭算符先作用得到 0，说明这里粒子数为 0，无需还原。
- 原本在 $`\vec{r}`$ 处的态是 $`|1\rangle`$（存在一个粒子），湮灭算符先作用得到 $`|0\rangle`$，这时产生算符再作用上去，把态还原成 $`|1\rangle`$，最终知道这里粒子数为 1。

**3. 总粒子数算符**

我们将上式的电子密度在全空间积分，就能得到总的粒子数算符：

```math
\hat{N} = \int d\vec{r} \, \hat{\psi}^\dagger(\vec{r}) \hat{\psi}(\vec{r}) \qquad\text{(72)}
```

这个算符的本征值只能为非负整数。

**4. 场算符的非厄米性**

我们已经知道：

```math
\hat{\psi}^\dagger(\vec{r}) \neq \hat{\psi}(\vec{r}) \qquad\text{(73)}
```

因此，场算符不是厄米的，它本身不是一个可观测量。

---

## 激子模型

### 相互作用的二次量子化

上面我们所做的一切都是为了将式（3） 最后一项的双体相互作用表达成二次量子化形式。在求得了场算符以后，我们重新回到上面的双体相互作用项：

```math
\frac{1}{2}\sum_{i \neq j} \frac{e^2}{|\mathbf{r}_i - \mathbf{r}_j|} = \frac{1}{2}\sum_{i \neq j} V(\mathbf{r}_i - \mathbf{r}_j) \qquad\text{(74)}
```

我们将其写为关于 $`V`$ 的函数，$`V`$ 代表两体相互作用势函数，方便后续研究。

我们将 $`V`$ 从一次量子化（区分粒子编号）翻译成二次量子化（只看占据数）。对于任意算符 $`\hat{O}`$，我们都可以使用式（53） $`\sum_n |n\rangle \langle n| = \hat{1}`$ 插入完备性表示：

```math
\hat{O} = \sum_{m,n} |m\rangle\langle m| \hat{O}|n\rangle\langle n| \qquad\text{(75)}
```

其中 $`|n\rangle`$ 为初态，$`\langle m|`$ 为末态，$`\langle m| \hat{O}|n\rangle`$ 为算符 $`\hat{O}`$ 在该基底下的矩阵元。

因此，我们可以将相互作用势写作如下形式：

```math
\begin{aligned}
\hat{V} &= \hat{1} \cdot \hat{V} \cdot \hat{1} \\
&= \left( \sum_{k,l} |kl\rangle \langle kl| \right) \hat{V} \left( \sum_{m,n} |mn\rangle \langle mn| \right) \\
&= \sum_{k,l,m,n} |kl\rangle \, \langle kl | \hat{V} | mn \rangle \, \langle mn|
\end{aligned} \qquad\text{(76)}
```

其中 $`\langle kl | \hat{V} | mn \rangle`$ 是矩阵元 $`V_{klmn}`$，它描述了这个过程发生的概率幅。我们可以将其展开为：

```math
\langle kl | V | mn \rangle = \iint d\vec{r}_1 \, d\vec{r}_2 \, \phi_k^*(\vec{r}_1) \phi_l^*(\vec{r}_2) V(\vec{r}_1 - \vec{r}_2) \phi_m(\vec{r}_1) \phi_n(\vec{r}_2) \qquad\text{(77)}
```

最右侧的 $`\phi_m \phi_n`$ 为初态，$`\phi_k^* \phi_l^*`$ 为末态，中间为相互作用。上式的物理含义是：初态两个粒子的概率幅 × 相互作用强度 × 末态两个粒子的概率幅。其中，相互作用强度代表权重——如果两个粒子距离近，权重就大。

算符 $`|kl\rangle \langle mn|`$ 的物理意义是：如果系统处于 $`m, n`$ 态，就将状态改为 $`k, l`$，写成二次量子化的形式为：

```math
|kl\rangle \langle mn| = \hat{c}_k^\dagger \hat{c}_l^\dagger \hat{c}_n \hat{c}_m \qquad\text{(78)}
```

式（76） 代表了：$`m, n`$ 态上的粒子在发生相互作用以后，被湮灭算符 $`\hat{c}_n \hat{c}_m`$ 消灭掉，然后使用产生算符 $`\hat{c}_k^\dagger \hat{c}_l^\dagger`$ 在 $`k, l`$ 态上产生粒子。

> **注意：** 这里下标不能随意替换，需要保证和矩阵元一致。最外层对应粒子 1 从 $`m`$ 态到 $`k`$ 态的转变，内层代表粒子 2 从 $`n`$ 态到 $`l`$ 态的转变。

我们将式（74） 重新写成二次量子化的形式：

```math
H_{\text{int}} = \frac{1}{2} \sum_{k,l,m,n} \langle kl | \hat{V} | mn \rangle \, \hat{c}_k^\dagger \hat{c}_l^\dagger \hat{c}_n \hat{c}_m \qquad\text{(79)}
```

并且我们了解了中间 $`\langle kl | \hat{V} | mn \rangle`$ 可以用积分写出来。因此，整个双体相互作用可以写作：

```math
H_{\text{int}} = \frac{1}{2} \sum_{klmn} \left[ \iint d\vec{r} \, d\vec{r}' \, \phi_k^*(\vec{r}) \phi_l^*(\vec{r}') V(\vec{r}-\vec{r}') \phi_m(\vec{r}) \phi_n(\vec{r}') \right] \hat{c}_k^\dagger \hat{c}_l^\dagger \hat{c}_n \hat{c}_m \qquad\text{(80)}
```

我们将带有相同空间变量的项分组放在一起：

```math
H_{\text{int}} = \frac{1}{2} \iint d\vec{r} \, d\vec{r}' \, V(\vec{r}-\vec{r}') \left[ \sum_k \phi_k^*(\vec{r}) \hat{c}_k^\dagger \right] \left[ \sum_l \phi_l^*(\vec{r}') \hat{c}_l^\dagger \right] \left[ \sum_n \phi_n(\vec{r}') \hat{c}_n \right] \left[ \sum_m \phi_m(\vec{r}) \hat{c}_m \right] \qquad\text{(81)}
```

根据之前推导的场算符的定义（式（60） 和式 61），我们可以对应上面方括号内的四项：

```math
\begin{aligned}
\sum_k \phi_k^*(\vec{r}) \hat{c}_k^\dagger &\longrightarrow \hat{\psi}^\dagger(\vec{r}) \\
\sum_l \phi_l^*(\vec{r}') \hat{c}_l^\dagger &\longrightarrow \hat{\psi}^\dagger(\vec{r}') \\
\sum_n \phi_n(\vec{r}') \hat{c}_n &\longrightarrow \hat{\psi}(\vec{r}') \\
\sum_m \phi_m(\vec{r}) \hat{c}_m &\longrightarrow \hat{\psi}(\vec{r})
\end{aligned} \qquad\text{(82)}
```

我们就得到了最终的二次量子化表述的双体相互作用公式：

```math
H_{\text{int}} = \frac{1}{2} \iint d\vec{r} \, d\vec{r}' \, \hat{\psi}^\dagger(\vec{r}) \hat{\psi}^\dagger(\vec{r}') V(\vec{r}-\vec{r}') \hat{\psi}(\vec{r}') \hat{\psi}(\vec{r}) \qquad\text{(83)}
```

或者，为了保证 $`\vec{r}'`$ 处和 $`\vec{r}`$ 处的算符是配对的，可以写作：

```math
H_{\text{int}} = \frac{1}{2} \iint d\vec{r} \, d\vec{r}' \, V(\vec{r}-\vec{r}') \, \hat{\psi}^\dagger(\vec{r}) \hat{\psi}^\dagger(\vec{r}') \hat{\psi}(\vec{r}') \hat{\psi}(\vec{r}) \qquad\text{(84)}
```

### 双带近似

在实际的晶体中存在大量能级，但是为了研究激子，我们仅关注激子涉及的轨道，例如包含价带顶和导带底的基态激子。因此我们先考虑最简单的情况——价带顶的一个电子被激发到导带底（单激子态）。

场算符的完整定义是所有能级态的叠加：

```math
\hat{\psi}(\vec{r}) = \sum_{n, \vec{k}} \phi_{n,\vec{k}}(\vec{r}) \, \hat{c}_{n,\vec{k}} \qquad\text{(85)}
```

其中 $`n`$ 是能带索引，$`\vec{k}`$ 是波矢。$`\phi_{n,\vec{k}}(\vec{r})`$ 表示：处于第 $`n`$ 个能带、动量为 $`\vec{k}`$ 的那个电子，在位置 $`\vec{r}`$ 处的形状（权重）。在 DFT 计算中，它就是 Kohn–Sham (KS) 轨道。

这里我们使用双带近似——仅保留价带 $`n=v`$ 和导带 $`n=c`$，将其限制在这两个带上，且仅包含单个 $`\vec k`$ 点：

```math
\hat{\psi}(\vec{r}) \approx \sum_{\vec{k}} \phi_{c,\vec{k}}(\vec{r}) \hat{c}_{c,\vec{k}} + \sum_{\vec{k}} \phi_{v,\vec{k}}(\vec{r}) \hat{c}_{v,\vec{k}} \equiv \hat{\psi}_c + \hat{\psi}_v \qquad\text{(86)}
```

将式（86） 代入式（83），可以得到仅包含价带、导带的两体相互作用：

```math
H_{\text{int}} = \frac{1}{2} \iint d\vec{r} \, d\vec{r}' \, (\hat{\psi}_c^\dagger + \hat{\psi}_v^\dagger)(\vec{r}) \cdot (\hat{\psi}_c^\dagger + \hat{\psi}_v^\dagger)(\vec{r}') \cdot V \cdot (\hat{\psi}_c + \hat{\psi}_v)(\vec{r}') \cdot (\hat{\psi}_c + \hat{\psi}_v)(\vec{r}) \qquad\text{(87)}
```

上式展开后总共 16 项，代表了仅包含价带、导带所有可能的过程。

> **注意：** 此时我们已经认为价带顶有一个电子被激发到导带底，已经形成了激子。我们现在要做的是研究已经形成的电子-空穴对之间的相互作用。

然而，这 16 项中并非所有项都有意义。例如：

1. $`\hat{\psi}_c^\dagger \hat{\psi}_c^\dagger \hat{\psi}_c \hat{\psi}_c`$：全是导带电子之间的相互作用，但我们考虑的单激子态此时导带仅有 1 个电子，双湮灭作用得 0，因此这一项在单激子态等于 0。
2. $`\hat{\psi}_v^\dagger \hat{\psi}_v^\dagger \hat{\psi}_v \hat{\psi}_v`$：代表激发完一个电子以后，价带中 $`N-1`$ 个价带电子两两之间的相互作用——这是价带背景的自相互作用，通常被吸收进基态能量或单粒子项中，不直接影响激子的结合能。
3. $`\hat{\psi}_c^\dagger \hat{\psi}_c^\dagger \hat{\psi}_v \hat{\psi}_v`$：同时消灭两个价带电子，产生两个导带电子（双激发），不属于单激子过程。

因此，我们需要的是在 $`\vec{r}`$ 处理导带电子（$`\hat{\psi}_c`$ 与 $`\hat{\psi}_c^\dagger`$）以及在 $`\vec{r}'`$ 处理价带电子（$`\hat{\psi}_v`$ 与 $`\hat{\psi}_v^\dagger`$）的项。由于 $`\vec{r}`$ 与 $`\vec{r}'`$ 是等价的（积分对称性），可抵消掉前面的 $`1/2`$ 系数，因此保留的项仅为：

```math
\hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_v^\dagger(\vec{r}') V(\vec{r}-\vec{r}') \hat{\psi}_v(\vec{r}') \hat{\psi}_c(\vec{r}) \qquad\text{(88)}
```

算符从右向左作用，其含义依次是：

1. $`\hat{\psi}_c(\vec{r})`$：在 $`\vec{r}`$ 处消灭那个唯一的导带电子。
2. $`\hat{\psi}_v(\vec{r}')`$：在 $`\vec{r}'`$ 处消灭一个价带背景电子。
3. $`V(\vec{r}-\vec{r}')`$：计算这两个电子之间的库仑相互作用。
4. $`\hat{\psi}_v^\dagger(\vec{r}')`$：把那个价带电子重新放回 $`\vec{r}'`$。
5. $`\hat{\psi}_c^\dagger(\vec{r})`$：把导带电子重新放回 $`\vec{r}`$。

### 双电子到电子-空穴对

在上面的式（88） 中，我们描述的全是电子和电子之间的相互作用。然而，空穴本质就是电子的缺失，因此我们可以改用空穴产生/湮灭场算符代替价带电子算符。对应关系为：消灭价带电子 $`\hat{\psi}_v`$ 等于产生空穴 $`\hat{\psi}_h^\dagger`$；产生价带电子 $`\hat{\psi}_v^\dagger`$ 等于消灭空穴 $`\hat{\psi}_h`$。直接替换可得：

```math
H_{\text{int}} = \iint d\vec r \, d\vec r' \, V(\vec r-\vec r') \cdot \hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_h(\vec{r}') \hat{\psi}_h^\dagger(\vec{r}') \hat{\psi}_c(\vec{r}) \qquad\text{(89)}
```

但是目前的顺序并不是"左产生右湮灭"的标准正规序，因此我们需要交换算符顺序。由于是费米子，交换顺序要带一个负号。根据反对易关系 $`\{ \hat{\psi}_h(\vec{r}'), \hat{\psi}_h^\dagger(\vec{r}') \} = \delta(\vec{r}'-\vec{r}')`$ 可得：

```math
\hat{\psi}_h(\vec{r}') \hat{\psi}_h^\dagger(\vec{r}') = \delta(\vec{r}' - \vec{r}') - \hat{\psi}_h^\dagger(\vec{r}') \hat{\psi}_h(\vec{r}') \qquad\text{(90)}
```

因为算符坐标都是 $`\vec{r}'`$，所以 $`\delta(\vec{r}' - \vec{r}') = \delta(\mathbf 0)`$，这代表无穷大的局域贡献，需要通过正则化吸收到单粒子能量中。具体地，把这一项代入式（89） 的积分可得：

```math
H_{\delta} = \int d\vec{r} \, \hat{\psi}_c^\dagger(\vec{r}) \left[ \int d\vec{r}' \, \rho_{\text{valence}}(\vec{r}') V(\vec{r}-\vec{r}') \right] \hat{\psi}_c(\vec{r}) \qquad\text{(91)}
```

其中 $`\hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_c(\vec{r})`$ 是导带电子的密度算符，中间积分描述了导带电子与所有价带电子之间的库仑相互作用。因此整体的物理意义是：导带的那个电子与所有价带背景电子的库仑作用。我们可以将这一项并入到单粒子哈密顿量的本征值中去，双体相互作用部分仅计算激子相对于基态的能量变化。

因此，我们最终得到了：

```math
H_{\text{exc}} = -\iint d\vec r \, d\vec r' \, \hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_h^\dagger(\vec{r}') V(\vec{r}-\vec{r}') \hat{\psi}_h(\vec{r}') \hat{\psi}_c(\vec{r}) \qquad\text{(92)}
```

上式中，本来应该是 $`V`$ 的电子斥力，由于交换算符带来变号，变成了**电子-空穴吸引相互作用**，这就是激子能够结合在一起的原因。

> **注意：**
>
> - 哈密顿量 $`H_{\text{exc}}`$ 中仅显式包含双体相互作用项，但在数值计算上已经隐含了背景电荷的修正。例如计算带隙得到 1.5 eV，这个数值已经扣除了背景电荷、核作用等。
> - $`H_{\text{exc}}`$ 在激子理论中等于**电子-空穴的有效双体相互作用**，是已经包含了所有背景电子与离子影响后的、被屏蔽的双体相互作用。当我们选择价带、导带的那一刻，它已经包含了所有价带电子彼此的排斥、激子与离子背景的平衡效果——这是一个我们经过重整化后的"真空能级"。

### 激子哈密顿量和激子态

我们前面推导出来的只是相互作用势能项。现在我们写出激子的整体哈密顿量，同时包含动能项和势能项：

```math
\begin{aligned}
H_{\text{total}} = & \int d\vec{r}_e \, \hat{\psi}_c^\dagger(\vec{r}_e) \left[ -\frac{\hbar^2 \nabla_e^2}{2m_e^*} + E_g \right] \hat{\psi}_c(\vec{r}_e) \\
& + \int d\vec{r}_h \, \hat{\psi}_h^\dagger(\vec{r}_h) \left[ -\frac{\hbar^2 \nabla_h^2}{2m_h^*} \right] \hat{\psi}_h(\vec{r}_h) \\
& - \iint d\vec{r}_e \, d\vec{r}_h \, \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) V(\vec{r}_e-\vec{r}_h) \hat{\psi}_h(\vec{r}_h) \hat{\psi}_c(\vec{r}_e)
\end{aligned} \qquad\text{(93)}
```

第一项为电子动能项，其中 $`m_e^*`$ 为**电子有效质量**；第二项为空穴动能项，其中 $`m_h^*`$ 为**空穴有效质量**；第三项为我们以上推导出的电子-空穴吸引相互作用能。在电子动能项中还包含一项带隙值 $`E_g`$，这是电子跃迁到导带必须跨过的能量。

我们现在得到了激子哈密顿量，需要将其作用在激子波函数上。激子波函数我们用如下形式表示：

```math
| \Psi_{\text{exc}} \rangle = \sum_{\vec{r}_e, \vec{r}_h} \Phi(\vec{r}_e, \vec{r}_h) \, \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) | G \rangle \qquad\text{(94)}
```

从右往左看：$`| G \rangle`$ 是基态（价带满电子、导带全空）；$`\hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h)`$ 在 $`\vec{r}_h`$ 位置创造一个价带空穴，并在 $`\vec{r}_e`$ 位置创造一个导带电子；$`\Phi(\vec{r}_e, \vec{r}_h)`$ 是电子出现在 $`\vec{r}_e`$ 且空穴出现在 $`\vec{r}_h`$ 的概率幅（在均匀晶体中仅与相对距离 $`\vec{r}_e - \vec{r}_h`$ 有关）。

> **说明：** 激子波函数的完整图像可以理解为一个弥散在整个晶体中的氢原子（电子-空穴束缚态）。

### Wannier 方程

我们将上面得到的激子哈密顿量作用在激子态上。由于项数较多且每一项较复杂，我们将每一项分开看。

**(1) 电子动能项作用：**

```math
\hat{T}_e |\Psi_{\text{exc}}\rangle = \sum_{\vec{r}_e, \vec{r}_h} \Phi(\vec{r}_e, \vec{r}_h) \int d\vec{r} \, \hat{\psi}_c^\dagger(\vec{r}) \left[ \hat{O}_e(\vec{r}) \right] \hat{\psi}_c(\vec{r}) \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(95)}
```

为了简化，记 $`\hat{O}_e = -\frac{\hbar^2 \nabla^2}{2m_e^*} + E_g`$。我们主要关注的是算符部分如何相互作用：

- 在电子动能哈密顿量 $`\hat{T}_e`$ 中，最右侧的电子湮灭算符 $`\hat{\psi}_c(\vec{r})`$ 会越过数 $`\Phi(\vec{r}_e, \vec{r}_h)`$，因为它是一个复数（波函数的幅值），算符可以穿透它。因此求和与积分均可往前提。
- 后面三个算符作用在基态上：

```math
\hat{\psi}_c(\vec{r}) \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(96)}
```

前两个都是导带相关的算符，第三个是价带（空穴）产生算符，因此前两个算符可以整体与第三个算符互换（它们之间反对易子为零，互不干扰），但需注意每次互换带来的负号。将 $`\hat{\psi}_h^\dagger(\vec{r}_h)`$ 向前提，可得：

```math
\dots \hat{\psi}_h^\dagger(\vec{r}_h) \, \hat{\psi}_c^\dagger(\vec{r}_e) \, \hat{\psi}_c(\vec{r}) \, |G\rangle \qquad\text{(97)}
```

> **注意：** 这里交换算符位置时，因为反对易关系需要相应地加负号；最终偶数次交换符号回到正号。

依旧看电子湮灭算符 $`\hat{\psi}_c(\vec{r})`$，它和紧跟在后面的 $`\hat{\psi}_c^\dagger(\vec{r}_e)`$ 满足反对易关系（式 62）：$`\{ \hat{\psi}_c(\vec{r}), \hat{\psi}_c^\dagger(\vec{r}_e) \} = \delta(\vec{r} - \vec{r}_e)`$。可得：

```math
\hat{\psi}_c(\vec{r}) \hat{\psi}_c^\dagger(\vec{r}_e) = \delta(\vec{r} - \vec{r}_e) - \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_c(\vec{r}) \qquad\text{(98)}
```

这个式子作用在 $`|G\rangle`$ 上：

- 第一项 $`\delta(\vec{r} - \vec{r}_e) |G\rangle`$ 保留。
- 第二项 $`-\hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_c(\vec{r}) |G\rangle`$ 中，湮灭算符先作用在基态上，但基态的导带本身就没有电子，因此这项直接等于 0。

整理可得：

```math
\hat{T}_e |\Psi_{\text{exc}}\rangle = \sum_{\vec{r}_e, \vec{r}_h} \Phi(\vec{r}_e, \vec{r}_h) \int d\vec{r} \, \hat{\psi}_c^\dagger(\vec{r}) \left[ \hat{O}_e(\vec{r}) \right] \delta(\vec{r} - \vec{r}_e) \, \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(99)}
```

> **注意：** 这里微分算符 $`\hat{O}_e(\vec{r})`$ 作用在 $`\delta`$ 函数上，对 $`\delta`$ 函数求导。根据 $`\delta`$ 函数的性质：
>
> ```math
> \int d\vec{r} \, f(\vec{r}) \, \nabla^2 \delta(\vec{r}-\vec{r}_e) = \nabla^2 f(\vec{r}_e) \qquad\text{(100)}
> ```
>
> 积分 $`\int d\vec{r}`$ 和 $`\delta(\vec{r} - \vec{r}_e)`$ 相抵消——所有 $`\vec{r}`$ 变成 $`\vec{r}_e`$：$`\hat{\psi}_c^\dagger(\vec{r})`$ 变成 $`\hat{\psi}_c^\dagger(\vec{r}_e)`$，微分算符 $`\hat{O}_e(\vec{r})`$ 变成 $`\hat{O}_e(\vec{r}_e)`$；并且因为 $`\Phi`$ 是关于 $`\vec{r}_e`$ 的函数，这个微分算符现在直接对 $`\Phi`$ 里的 $`\vec{r}_e`$ 求导。

整理可得：

```math
\hat{T}_e |\Psi_{\text{exc}}\rangle = \sum_{\vec{r}_e, \vec{r}_h} \left[ \left( -\frac{\hbar^2 \nabla_{\vec{r}_e}^2}{2m_e^*} + E_g \right) \Phi(\vec{r}_e, \vec{r}_h) \right] \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(101)}
```

**(2) 空穴动能项作用：**

类似电子动能项，这里不再做详细推导。同样地，所有的 $`\vec{r}`$ 都变成了 $`\vec{r}_h`$，可得：

```math
\hat{T}_h |\Psi_{\text{exc}}\rangle = \sum_{\vec{r}_e, \vec{r}_h} \left[ \left( -\frac{\hbar^2 \nabla_{\vec{r}_h}^2}{2m_h^*} \right) \Phi(\vec{r}_e, \vec{r}_h) \right] \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(102)}
```

**(3) 相互作用项作用：**

将系数和积分全部提到前面：

```math
\hat{V} |\Psi_{\text{exc}}\rangle = -\sum_{\vec{r}_e, \vec{r}_h} \Phi(\vec{r}_e, \vec{r}_h) \iint d\vec{r} \, d\vec{r}' \, V(\vec{r}-\vec{r}') \times \left[ \hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_h^\dagger(\vec{r}') \hat{\psi}_h(\vec{r}') \hat{\psi}_c(\vec{r}) \right] \left[ \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \right] \qquad\text{(103)}
```

我们只关注两组算符之间的乘积：

```math
\hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_h^\dagger(\vec{r}') \, \hat{\psi}_h(\vec{r}') \, \hat{\psi}_c(\vec{r}) \cdot \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(104)}
```

其中电子和空穴湮灭算符分别和右边的对应产生算符运用反对易关系：与"反对易子" $`\delta`$ 函数贡献结合，另一项中湮灭算符先作用于基态而得 0。因此式（104） 可以写作：

```math
\hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_h^\dagger(\vec{r}') \cdot \delta(\vec{r} - \vec{r}_e) \cdot \delta(\vec{r}' - \vec{r}_h) \cdot |G\rangle \qquad\text{(105)}
```

把原本的式子拼回去：

```math
\hat{V} |\Psi_{\text{exc}}\rangle = -\sum_{\vec{r}_e, \vec{r}_h} \Phi(\vec{r}_e, \vec{r}_h) \iint d\vec{r} \, d\vec{r}' \, V(\vec{r}-\vec{r}') \left[ \hat{\psi}_c^\dagger(\vec{r}) \hat{\psi}_h^\dagger(\vec{r}') \delta(\vec{r} - \vec{r}_e) \delta(\vec{r}' - \vec{r}_h) |G\rangle \right] \qquad\text{(106)}
```

双重积分被两个 $`\delta`$ 函数分别抵消——$`\delta`$ 函数强制让 $`d\vec{r}`$ 积分塌缩到 $`\vec{r} = \vec{r}_e`$，同理 $`d\vec{r}'`$ 塌缩到 $`\vec{r}' = \vec{r}_h`$。最后整理可得：

```math
\hat{V} |\Psi_{\text{exc}}\rangle = \sum_{\vec{r}_e, \vec{r}_h} \left[ -V(\vec{r}_e - \vec{r}_h) \Phi(\vec{r}_e, \vec{r}_h) \right] \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(107)}
```

**(4) 合并得本征方程**

最后，我们将上面所有项加起来，让它等于激子总能量 $`E |\Psi_{\text{exc}}\rangle`$：

```math
\sum_{\vec{r}_e, \vec{r}_h} \left\{ \left[ -\frac{\hbar^2 \nabla_{\vec{r}_e}^2}{2m_e^*} + E_g -\frac{\hbar^2 \nabla_{\vec{r}_h}^2}{2m_h^*} - V(\vec{r}_e - \vec{r}_h) \right] \Phi(\vec{r}_e, \vec{r}_h) \right\} \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle = \sum_{\vec{r}_e, \vec{r}_h} \left\{ E \cdot \Phi(\vec{r}_e, \vec{r}_h) \right\} \hat{\psi}_c^\dagger(\vec{r}_e) \hat{\psi}_h^\dagger(\vec{r}_h) |G\rangle \qquad\text{(108)}
```

由于左右两边的基底向量相同且对所有项均成立，大括号 $`\{\dots\}`$ 内的内容必须相等。于是我们仅保留系数方程：

```math
\left[ -\frac{\hbar^2 \nabla_{e}^2}{2m_e^*} - \frac{\hbar^2 \nabla_{h}^2}{2m_h^*} - V(\vec{r}_e - \vec{r}_h) \right] \Phi(\vec{r}_e, \vec{r}_h) = (E - E_g) \Phi(\vec{r}_e, \vec{r}_h) \qquad\text{(109)}
```

上式被称为 **Wannier 激子方程**。

我们将 Wannier 方程和氢原子薛定谔方程比较一下：

```math
\left[ -\frac{\hbar^2 \nabla_e^2}{2m_0} - \frac{\hbar^2 \nabla_p^2}{2M_p} - \frac{e^2}{4\pi\epsilon_0 |\vec{r}_e - \vec{r}_p|} \right] \Psi(\vec{r}_e, \vec{r}_p) = E_{\text{total}} \Psi(\vec{r}_e, \vec{r}_p) \qquad\text{(110)}
```

上式为氢原子方程。可以看出，Wannier 方程实际上描述的是晶体中的"氢原子模型"，二者的数学形式完全一致。

---

[总目录](#目录)　·　[下一页 · GW 近似与准粒子能量](chapters/02-gw.md)
