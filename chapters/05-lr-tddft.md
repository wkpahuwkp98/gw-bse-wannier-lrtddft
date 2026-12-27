# LR-TDDFT、OT-SRSH 与参考文献

[上一页](04-rt-tddft.md)　·　[总目录](../exciton-tddft.md#目录)

### LR-TDDFT

#### 微扰密度矩阵演化

RT-TDDFT 是从时域里直接追踪电子密度随外场的变化，那么 LR-TDDFT 则是通过给它一个微小震颤，在频域里直接算出它的固有频率。

哈密顿量可以写成如下表示：

```math
\mathbf{H}(t) = \mathbf{H}^{(0)} + \delta v_{KS}(\mathbf{r}, t) \qquad\text{(363)}
```

其中，$`\mathbf{H}^{(0)}`$ 是式（286）给出的哈密顿量。后面 $`\delta v_{KS}(\mathbf{r}, t)`$ 代表给出的微小扰动。

在 $`t>0`$ 时刻，体系的密度矩阵和哈密顿量为基态与一阶微小扰动的叠加：

```math
\mathbf{P}(t) = \mathbf{P}^{(0)} + \delta\mathbf{P}(t), \qquad \mathbf{H}(t) = \mathbf{H}^{(0)} + \delta\mathbf{H}(t) \qquad\text{(364)}
```

我们把上式代入 LvN 方程，即式（284）可得：

```math
i\frac{\partial}{\partial t}\bigl[\mathbf{P}^{(0)} + \delta\mathbf{P}\bigr] = \bigl[\mathbf{H}^{(0)} + \delta\mathbf{H},\ \mathbf{P}^{(0)} + \delta\mathbf{P}\bigr] \qquad\text{(365)}
```

然后把右边的对易式展开，并按照微扰阶数分类：

```math
i\frac{\partial\,\delta\mathbf{P}}{\partial t} = \underbrace{[\mathbf{H}^{(0)}, \mathbf{P}^{(0)}]}_{\text{零阶}} + \underbrace{[\mathbf{H}^{(0)}, \delta\mathbf{P}] + [\delta\mathbf{H}, \mathbf{P}^{(0)}]}_{\text{一阶}} + \underbrace{[\delta\mathbf{H}, \delta\mathbf{P}]}_{\text{二阶}} \qquad\text{(366)}
```

> **注意：**
>
> - 左边本来是 $`\mathbf{P}^{(0)} + \delta\mathbf{P}`$，但是由于 $`\mathbf{P}^{(0)}`$ 是基态，与时间无关，因此带有 $`\mathbf{P}^{(0)}`$ 的一项舍去，仅保留 $`i\frac{\partial\,\delta\mathbf{P}}{\partial t}`$ 这项。
>
> - 同时，根据线性响应理论的定义，可以舍去二阶无穷小项 $`[\delta\mathbf{H}, \delta\mathbf{P}]`$。

在微扰理论中，不同阶数的方程必须独立成立，其中零阶项为：

```math
[\mathbf{H}^{(0)}, \mathbf{P}^{(0)}] = 0 \qquad\text{(367)}
```

这个式子我们上面推导过，基态无外场不会演化。

在 KS 轨道基底下，$`\mathbf{H}^{(0)}`$ 是一个对角矩阵，其对角元就是 KS 轨道能量 $`\epsilon_{p\sigma}`$，这个我们上面也了解过：

```math
H^{(0)}_{pq,\sigma} = \epsilon_{p\sigma}\,\delta_{pq} \qquad\text{(368)}
```

其中，我们定义 $`\sigma`$ 为自旋下标，$`p, q`$ 为轨道下标，代表广义 KS 轨道编号。

> **注意：**
>
> - 在习惯约定中，$`i, j, k, l`$ 通常专门指代已占据轨道，即 Occupied orbital。$`a, b, c, d`$ 通常专门指代未占据的虚轨道，即 Virtual orbital，或者叫 Unoccupied orbital。$`p, q, r, s`$ 则是泛指，既可能是占据轨，也可能是虚轨。
> - $`H^{(0)}_{pq,\sigma}`$ 指的就是，在自旋为 $`\sigma`$ 的哈密顿矩阵中，第 $`p`$ 行、第 $`q`$ 列的那个数字，这也是本征轨道能级。这个我们之前又双了解过了。

既然 $`\mathbf{H}^{(0)}`$ 和 $`\mathbf{P}^{(0)}`$ 对易，那么 $`\mathbf{P}^{(0)}`$ 在这个基底下也必须是对角的。它的矩阵元就是占据数 $`f_{p\sigma}`$：

```math
P^{(0)}_{pq,\sigma} = f_{p\sigma}\,\delta_{pq} \qquad\text{(369)}
```

其中，占据态 $`f=1`$，空态 $`f=0`$。

接下来我们处理剩余的一阶方程：

```math
i\frac{\partial\,\delta\mathbf{P}}{\partial t} = [\mathbf{H}^{(0)}, \delta\mathbf{P}] + [\delta\mathbf{H}, \mathbf{P}^{(0)}] \qquad\text{(370)}
```

我们将两个对易子拆开，然后将上面我们得到的式（369）和式（368）代入：

1. 第一个对易子：

```math
[\mathbf{H}^{(0)}, \delta\mathbf{P}]_{pq,\sigma} = \sum_r\bigl(H^{(0)}_{pr,\sigma}\,\delta P_{rq,\sigma} - \delta P_{pr,\sigma}\,H^{(0)}_{rq,\sigma}\bigr) = (\epsilon_{p\sigma} - \epsilon_{q\sigma})\,\delta P_{pq,\sigma} \qquad\text{(371)}
```

2. 第二个对易子：

```math
[\delta\mathbf{H}, \mathbf{P}^{(0)}]_{pq,\sigma} = \sum_r\bigl(\delta H_{pr,\sigma}\,P^{(0)}_{rq,\sigma} - P^{(0)}_{pr,\sigma}\,\delta H_{rq,\sigma}\bigr) = (f_{q\sigma} - f_{p\sigma})\,\delta H_{pq,\sigma} \qquad\text{(372)}
```

我们重新代回式（370），可以得到一阶演化方程：

```math
i\frac{\partial\,\delta P_{pq,\sigma}}{\partial t} = (\epsilon_{p\sigma} - \epsilon_{q\sigma})\,\delta P_{pq,\sigma} + (f_{q\sigma} - f_{p\sigma})\,\delta H_{pq,\sigma} \qquad\text{(373)}
```

> **注意：**
>
> - 在两个对易子中，下标 $`r`$ 只代表遍历整个矩阵的临时下标。$`H^{(0)}`$ 是一个对角矩阵。这意味着，在 $`H^{(0)}_{pr}`$ 中，只有当行号等于列号（即 $`r = p`$）时，它才不为 0，其他所有 $`r \neq p`$ 的地方，它全都是 0。因此：
>
> ```math
> \sum_r H^{(0)}_{pr,\sigma} \delta P_{rq,\sigma} = \epsilon_{p\sigma} \delta P_{pq,\sigma} \qquad\text{(374)}
> ```
>
> 整个式子中，$`r`$ 全被坍缩到了 $`p`$。（这个好像前面也有过解释，但写都写了还是算了）

> **注意：**
>
> - 在式（373）中，我们看 $`(f_{q\sigma} - f_{p\sigma})`$ 这一项，如果 $`p`$ 和 $`q`$ 都是占据态（$`1-1=0`$）或者都是虚态（$`0-0=0`$），那么这一项会直接为 0，这时式（373）式会变成：
>
> ```math
> i\frac{\partial\,\delta P_{pq,\sigma}}{\partial t} = (\epsilon_{p\sigma} - \epsilon_{q\sigma})\,\delta P_{pq,\sigma} + \mathbf{0} \qquad\text{(375)}
> ```
>
> - 我们注意到一个函数的导数等于常数乘它本身的函数，应该是指数函数，因此我们可以写出它的通解：
>
> ```math
> y(t) = C \cdot e^{-i\omega t} \qquad\text{(376)}
> ```
>
> - 其中，常数 $`\omega = \epsilon_p - \epsilon_q`$，变量 $`y(t) = \delta P_{pq}(t)`$。
>
> - $`e^{-i\omega t}`$ 并不是一个单调递增或递减的指数，根据欧拉公式 $`e^{-ix} = \cos x - i\sin x`$，它是一个随时间永远振荡的正弦/余弦波。这就是叫它振子（Oscillator）的原因。
>
> - 为了求出来 C 是多少，我们考虑时间起点，即 $`t=0`$，这时电子处于基态，没有外场微扰，密度的变化量是 0，即：
>
> ```math
> y(0) = \delta P_{pq}(0) = 0 \qquad\text{(377)}
> ```
>
> - 此时把 $`t=0`$ 代入：
>
> ```math
> C = 0 \qquad\text{(378)}
> ```
>
> - 这意味着，$`\delta P_{pq}(t) \equiv 0`$，这说明了在 occ–occ 块（$`p,q`$ 同为占据）与 virt–virt 块（$`p,q`$ 同为虚轨）上，密度矩阵不会随外场发生任何变化（并非外场为零）。它也代表着，无论我们施加的外场多强，都无法改变密度矩阵中的“占据-占据 (occ-occ)”块和“虚-虚 (virt-virt)”块。外场必须把电子从占据轨道打到虚轨道，形成电子-空穴对。

依据上面的推导，我们需要定义两种激发模式：

1. 前向激发 (occ $`\to`$ virt)：

```math
X_{ia,\sigma}(t) \equiv \delta P_{ai,\sigma}(t) \qquad\text{(379)}
```

2. 去激发 (virt $`\to`$ occ)：

```math
Y_{ia,\sigma}(t) \equiv \delta P_{ia,\sigma}(t) \qquad\text{(380)}
```

> **说明：**
>
> - 在 KS 假想系统中，完美的基态是低于费米能级的轨道 100% 填满，高于费米能级的轨道 100% 全空。只有向前激发，没有去激发。
>
> - 然而，真实的基态会由于电子相互排斥而发生量子涨落，会有微小的双重激发成分，电子会有成对跃迁到虚轨道，然后瞬间再返回。
>
> - 这代表着，我们前面 $`(f_{q\sigma} - f_{p\sigma})`$ 推导的这一项在实际当中不会完全严格为 0。因此，我们考虑 KS 假想系统，电子之间没有排斥，不会发生量子涨落，基态是完美的单一斯拉特行列式。因此，我们可以在这个系统中让 $`(f_q - f_p)`$ 严格等于 0。
>

> **说明：**
>
> - 在向前激发中，我们定义从占据激发到空态。令 $`X_{ia} = \delta P_{ai}`$，这意味着在通式中，我们要令行标 $`p = a`$（虚轨），列表 $`q = i`$（占据轨）。（同我们前面式（368）下的习惯约定）
>
> - 能量项变成了 $`\epsilon_a - \epsilon_i`$，占据数因子变成了：$`f_i - f_a = 1`$。
>
> - 因此，向前激发变成了：
>
> ```math
> i\frac{\partial X_{ia,\sigma}}{\partial t} = (\epsilon_{a\sigma} - \epsilon_{i\sigma})\,X_{ia,\sigma} + (+1)\delta H_{ai,\sigma} \qquad\text{(381)}
> ```
>
> - 同理，在去激发中，我们定义从空态到占据态。令 $`Y_{ia} = \delta P_{ia}`$，令行标 $`p = i`$（占据轨），列表 $`q = a`$（虚轨）。同理能量和占据数因子也都如此，可得：
>
> - $`\displaystyle i\frac{\partial Y_{ia,\sigma}}{\partial t} = -(\epsilon_{a\sigma} - \epsilon_{i\sigma})\,Y_{ia,\sigma} - \delta H_{ia,\sigma} \qquad\text{(382)}`$
>
> - 在去激发中，我们写 $`Y_{ia}`$ 而不是 $`Y_{ai} = \delta P_{ia}`$，这是为了统一跃迁通道，以及后续构建 Casida 矩阵对齐维度。我们把“一个空穴在 $`i`$，一个电子在 $`a`$”的这对组合，定义为一个激子通道。并且，在 Casida 方程中（下节），为了能让向量 $`\mathbf{X}`$ 和向量 $`\mathbf{Y}`$ 能够上下拼接，并且能够和同一个大矩阵相乘，它们的维度必须绝对一样，并且元素的排序也必须绝对一样，因此我们这里考虑写成 $`Y_{ia}`$。

#### 微扰哈密顿量与 Hartree–xc 耦合核

我们来看哈密顿量，即式（286）这一项，但是由于 LR-TDDFT 不会在时域求解，因此所有的密度都锁定在基态电子密度上，所有的时间都被抹掉：

```math
\mathbf{H}^{(0)} = -\frac{1}{2}\nabla^2 + v_{ext}^{(0)}(\mathbf{r}) + v_H[\rho^{(0)}](\mathbf{r}) + v_{xc}[\rho^{(0)}](\mathbf{r}) \qquad\text{(383)}
```

上式不管，因为它不随时间改变，我们来到微扰项 $`\delta v_{KS}(\mathbf{r}, t)`$，由于微扰作用在整个哈密顿量，因此除了动能是准确的，其他的均受到一个微扰势：

```math
\delta v_{KS}(\mathbf{r}, t) = \delta v_{ext}(\mathbf{r}, t) + \delta v_H(\mathbf{r}, t) + \delta v_{xc}(\mathbf{r}, t) \qquad\text{(384)}
```

其中，$`\delta v_{ext}(\mathbf{r}, t)`$ 是真正受到的外界微扰，$`\delta v_H(\mathbf{r}, t)`$ 代表了外场导致电子云产生的微小扰动，因此经典的 Hartree 项也需要发生改变，$`\delta v_{xc}(\mathbf{r}, t)`$ 代表电子云发生扰动后，电子之间的泡利排斥和纠缠作用也会发生改变。

它代表了，电子是在外场和其他电子产生的反作用所驱动。

我们现在需要把密度变化和势能连接起来，把 $`\delta v_H`$ 和 $`\delta v_{xc}`$ 写成由 $`\delta \rho`$ 引起的积分：

```math
\delta v_H(\mathbf{r}, t) + \delta v_{xc}(\mathbf{r}, t) = \int \Big[ \frac{1}{|\mathbf{r} - \mathbf{r}'|} + f_{xc}(\mathbf{r}, \mathbf{r}') \Big] \delta \rho(\mathbf{r}', t) d\mathbf{r}' \qquad\text{(385)}
```

> **说明：**
>
> - 任何势能泛函 $`v[\rho](\mathbf{r})`$ 的一阶泰勒展开，其标准数学定义是（数学推导不做证明）：
>
> ```math
> \delta v(\mathbf{r}) = \int \frac{\delta v(\mathbf{r})}{\delta \rho(\mathbf{r}')} \delta \rho(\mathbf{r}') d\mathbf{r}' \qquad\text{(386)}
> ```
>
> - 它代表了空间某一点 $`\mathbf{r}`$ 的势能变化，等于全空间所有 $`\mathbf{r}'`$ 处的密度变化对它的影响总和。
>
> - 接下来我们分别对 Hartree 势，交换关联势进行展开，首先看 Hartree 势，它的定义是全空间电子云对某点 $`r`$：的库伦排斥：
>
> ```math
> v_H(\mathbf{r}) = \int \frac{\rho(\mathbf{r}'')}{|\mathbf{r} - \mathbf{r}''|} d\mathbf{r}'' \qquad\text{(387)}
> ```
>
> - 其中使用 $`\mathbf{r}''`$ 只是为了积分不重名。
>
> - 我们将其代入式（386），可得：
>
> ```math
> \delta v_H(\mathbf{r}) = \int \left[ \frac{\delta v_H(\mathbf{r})}{\delta \rho(\mathbf{r}')} \right] \delta \rho(\mathbf{r}') d\mathbf{r}' \qquad\text{(388)}
> ```
>
> ```math
> \frac{\delta v_H(\mathbf{r})}{\delta \rho(\mathbf{r}')} = \frac{\delta}{\delta \rho(\mathbf{r}')} \int \frac{\rho(\mathbf{r}'')}{|\mathbf{r} - \mathbf{r}''|} d\mathbf{r}'' \qquad\text{(389)}
> ```
>
> - 密度对自身求导，等于狄拉克 $`\delta`$ 函数，即 $`\frac{\delta \rho(\mathbf{r}'')}{\delta \rho(\mathbf{r}')} = \delta(\mathbf{r}'' - \mathbf{r}')`$。由于 $`\delta`$ 函数的过滤性质，积分坍缩，强制令 $`\mathbf{r}'' = \mathbf{r}'`$：
>
> ```math
> \frac{\delta v_H(\mathbf{r})}{\delta \rho(\mathbf{r}')} = \frac{1}{|\mathbf{r} - \mathbf{r}'|} \qquad\text{(390)}
> ```
>
> - 我们就能得到泰勒展开式中 Hartree 势的变化：
>
> ```math
> \delta v_H(\mathbf{r}) = \int \frac{1}{|\mathbf{r} - \mathbf{r}'|} \delta \rho(\mathbf{r}') d\mathbf{r}' \qquad\text{(391)}
> ```
>
> - 接下来我们看交换关联势：
>
> ```math
> \delta v_{xc}(\mathbf{r}) = \int \left[ \frac{\delta v_{xc}(\mathbf{r})}{\delta \rho(\mathbf{r}')} \right] \delta \rho(\mathbf{r}') d\mathbf{r}' \qquad\text{(392)}
> ```
>
> - 和 Hartree 势不同，我们并不知道交换关联势 $`v_{xc}`$ 长什么样子，我们只能把它对密度的导数记作另一种形式：
>
> ```math
> f_{xc}(\mathbf{r}, \mathbf{r}') \equiv \frac{\delta v_{xc}(\mathbf{r})}{\delta \rho(\mathbf{r}')} \qquad\text{(393)}
> ```
>
> - 我们把上式叫做**交换关联核**，记作 $`f_{xc}`$，重新代回去：
>
> ```math
> \delta v_{xc}(\mathbf{r}) = \int f_{xc}(\mathbf{r}, \mathbf{r}') \delta \rho(\mathbf{r}') d\mathbf{r}' \qquad\text{(394)}
> ```
>
> - 这时，我们可以把 Hartree 势和交换关联势两个加起来，得到：
>
> ```math
> \delta v_H(\mathbf{r}, t) + \delta v_{xc}(\mathbf{r}, t) = \int \Big[ \frac{1}{|\mathbf{r} - \mathbf{r}'|} + f_{xc}(\mathbf{r}, \mathbf{r}') \Big] \delta \rho(\mathbf{r}', t) d\mathbf{r}' \qquad\text{(395)}
> ```
>
> - 由于在 LR-TDDFT 中，这一切都是在任意给定的时刻 $`t`$ 发生的（在绝热近似下），需要给所有变量挂上时间标签 $`t`$。
>
> - 上式大括号中的就是**Hartree-xc 耦合核** $`f_{Hxc}(\mathbf{r}, \mathbf{r}')`$。

因此，微扰势变成了：

```math
\delta v_{KS}(\mathbf{r}, t) = \delta v_{ext}(\mathbf{r}, t) + \int f_{Hxc}(\mathbf{r}, \mathbf{r}') \delta \rho(\mathbf{r}', t) d\mathbf{r}' \qquad\text{(396)}
```

至此，我们的 LvN 方程就变为了：

```math
i \frac{\partial \delta\mathbf{P}(t)}{\partial t} = [\mathbf{H}^{(0)}, \delta\mathbf{P}(t)] + [\delta v_{KS}(t), \mathbf{P}^{(0)}] \qquad\text{(397)}
```

#### 傅里叶变换

在前面的近似中我们做了一个截断，扔掉了 $`[\delta\mathbf{H}, \delta\mathbf{P}]`$ 这个二阶项，这个截断使得现在这个体系是一个线性系统。而对于线性系统来说，如果用频率为 $`\omega`$ 的极其微弱的光去扰动电子云，那么它在达到稳态后，就只能以完全相同的频率 $`\omega`$ 跟着晃动。但是非线性系统则会产生 $`2\omega, 3\omega`$ 的倍频振荡。

因为电子云的频率已经被我们施加的外场锁定，既然频率一定，那么时间不再是未知的了，无非就是按照 $`\omega`$ 继续周期性起伏，我们现在需要解出来的就是，这个起伏的幅度有多大，以及有哪些轨道参与进来了。

根据傅里叶定理，任何复杂的含时信号，都可以被拆解成无数个不同频率的纯正弦/余弦波的叠加：

```math
\delta v_{\text{ext}}(t) = \int \delta v_{\text{ext}}(\omega) e^{-i\omega t} d\omega \qquad\text{(398)}
```

因此，我们把式（397）中，所有含时项都分离成空间振幅和时间相位：

```math
\delta\mathbf{P}(t) = \delta\mathbf{P}(\omega) e^{-i\omega t} \qquad\text{(399)}
```

```math
\delta v_{KS}(t) = \delta v_{KS}(\omega) e^{-i\omega t} \qquad\text{(400)}
```

因此，式（397）可以写作：

```math
i \frac{\partial}{\partial t} \Big[ \delta\mathbf{P}(\omega) e^{-i\omega t} \Big] = \Big[ \mathbf{H}^{(0)}, \delta\mathbf{P}(\omega) e^{-i\omega t} \Big] + \Big[ \delta v_{KS}(\omega) e^{-i\omega t}, \mathbf{P}^{(0)} \Big] \qquad\text{(401)}
```

等式左边，由于 $`\delta\mathbf{P}(\omega)`$ 已经不含时，因此相当于常数直接提出：

```math
i \frac{\partial}{\partial t} \Big[ \delta\mathbf{P}(\omega) e^{-i\omega t} \Big] = i \cdot \delta\mathbf{P}(\omega) \cdot \frac{\partial}{\partial t} \Big( e^{-i\omega t} \Big) = \omega \delta\mathbf{P}(\omega) e^{-i\omega t} \qquad\text{(402)}
```

等式右边，由于 $`e^{-i\omega t}`$ 并不是一个矩阵，它只是一个复数标量，可以不参与矩阵运算，因此可以从对易子中提取出来：

```math
\Big( [\mathbf{H}^{(0)}, \delta\mathbf{P}(\omega)] + [\delta v_{KS}(\omega), \mathbf{P}^{(0)}] \Big) e^{-i\omega t} \qquad\text{(403)}
```

因此式（401）可以写作：

```math
\omega \delta\mathbf{P}(\omega) = [\mathbf{H}^{(0)}, \delta\mathbf{P}(\omega)] + [\delta v_{KS}(\omega), \mathbf{P}^{(0)}] \qquad\text{(404)}
```

现在，时间 $`t`$ 从方程中消失。现在的未知数变成了 $`\omega`$（激发的能量）和 $`\delta\mathbf{P}(\omega)`$（在该能量下发生的轨道跃迁振幅）。

> **说明：**
>
> - 我们现在就可以给 $`\omega`$ 和 $`\delta\mathbf{P}(\omega)`$ 赋予“激发能”和“跃迁振幅”的物理意义，理由如下：
>
> - 对于 $`\omega`$ 其实是我们加的外场的频率，而在量子力学中，频率和能量是严格等价的，即 $`E = \hbar \omega`$。在原子单位制下，$`\hbar = 1`$，所以 $`E = \omega`$。既然这些特定的 $`\omega`$ 是体系能够自发共振的频率，那么根据玻尔的跃迁假设，它们就是体系吸收或发射光子时跨越的能级差。
>
> - 而密度矩阵的非对角元 $`\rho_{mn}`$ （从状态 $`m`$ 到状态 $`n`$）被称为量子相干性。它代表了体系同时处于状态 $`m`$ 和状态 $`n`$ 的叠加态的程度。
>
> - 我们讲密度矩阵投影到 KS 轨道基底，他指的就是权重，是很多对跃迁的线性组合。数值大小代表了在当前这个能量为 $`\omega`$ 的激发态中，电子从轨道 $`i`$ 跳到轨道 $`a`$ 这个特定通道，贡献了多大的比例。因此，我们把它叫做轨道跃迁振幅。

#### 响应理论

我们原来把式（404）中右边做过拆解，即式（371）和式（372），如果我们取密度算符的第 $`p`$ 行、第 $`q`$ 列的矩阵元：

```math
\omega \delta P_{pq}(\omega) = (\epsilon_p - \epsilon_q)\delta P_{pq}(\omega) + (f_q - f_p)\delta v_{KS, pq}(\omega) \qquad\text{(405)}
```

我们把显式的密度矩阵放在同一边：

```math
\delta P_{pq}(\omega) = \frac{f_q - f_p}{\omega - (\epsilon_p - \epsilon_q)} \delta v_{KS, pq}(\omega) \qquad\text{(406)}
```

上式是**响应理论**的核心，分子代表泡利不相容，只有 $`p`$ 和 $`q`$ 是一占一空时，响应才会存在，否则密度不会改变。分母代表了，当外场的能量 $`\omega`$ 刚好等于两个轨道的能量差，分母就会趋于 $`0`$。即使外场 $`\delta v`$ 极弱，但是整个体系的响应 $`\delta P`$ 也会被无限放大，代表激发态产生。

#### Casida 方程

看起来我们已经能够解出来密度矩阵了，但是 $`v_{KS, pq}`$ 里面还隐藏着密度矩阵，即式（396）：

```math
\delta v_{KS}(\mathbf{r}, \omega) = \delta v_{\text{ext}}(\mathbf{r}, \omega) + \int f_{Hxc}(\mathbf{r}, \mathbf{r}') \delta \rho(\mathbf{r}', \omega) d\mathbf{r}' \qquad\text{(407)}
```

我们在解 LvN 方程时需要它在 KS 轨道基底下的矩阵元。人话就是把它搞成一个矩阵，上面我们密度算符就投影在了 KS 轨道上，所以我们也把它投影到 KS 轨道上，做投影的数学定义为：

```math
V_{pq} = \int \phi_p^*(\mathbf{r}) V(\mathbf{r}) \phi_q(\mathbf{r}) d\mathbf{r} \qquad\text{(408)}
```

我们把式（407）代入：

```math
\delta v_{KS, pq}(\omega) = \int \phi_p^*(\mathbf{r}) \Big[ \delta v_{\text{ext}}(\mathbf{r}, \omega) + \int f_{Hxc}(\mathbf{r}, \mathbf{r}') \delta \rho(\mathbf{r}', \omega) d\mathbf{r}' \Big] \phi_q(\mathbf{r}) d\mathbf{r}  \qquad\text{(409)}
```

然后拆成两项，一项是外势的矩阵元，还有一项是内部回声项：

```math
\delta v_{KS, pq}(\omega) = \underbrace{\int \phi_p^*(\mathbf{r}) \delta v_{\text{ext}}(\mathbf{r}, \omega) \phi_q(\mathbf{r}) d\mathbf{r}}_{\text{外势矩阵元 } \delta v_{\text{ext}, pq}(\omega)} + \underbrace{\int \phi_p^*(\mathbf{r}) \left[ \int f_{Hxc}(\mathbf{r}, \mathbf{r}') \delta \rho(\mathbf{r}', \omega) d\mathbf{r}' \right] \phi_q(\mathbf{r}) d\mathbf{r}}_{\text{内部回声项}} \qquad\text{(410)}
```

根据前面式（261）（好远的推！），密度矩阵的定义，任意点的电子密度 $`\rho(\mathbf{r})`$，等于所有轨道的波函数乘积，再乘以它们在密度矩阵中的权重：

```math
\delta \rho(\mathbf{r}', \omega) = \sum_{r, s} \phi_r(\mathbf{r}') \phi_s^*(\mathbf{r}') \delta P_{rs}(\omega) \qquad\text{(411)}
```

我们代入式（410）的回声项：

```math
\int \phi_p^*(\mathbf{r}) \left[ \int f_{Hxc}(\mathbf{r}, \mathbf{r}') \delta \rho(\mathbf{r}', \omega) d\mathbf{r}' \right] \phi_q(\mathbf{r}) d\mathbf{r} = \int \phi_p^*(\mathbf{r}) \left[ \int f_{Hxc}(\mathbf{r}, \mathbf{r}') \Big( \sum_{r, s} \phi_r(\mathbf{r}') \phi_s^*(\mathbf{r}') \delta P_{rs}(\omega) \Big) d\mathbf{r}' \right] \phi_q(\mathbf{r}) d\mathbf{r} \qquad\text{(412)}
```

其中，$`\delta P_{rs}(\omega)`$ 是权重，只是一个数字，因此提出，同样可以提出求和符号：

```math
上式 = \sum_{r, s} \Bigg[ \int \int \phi_p^*(\mathbf{r}) \phi_q(\mathbf{r}) f_{Hxc}(\mathbf{r}, \mathbf{r}') \phi_r(\mathbf{r}') \phi_s^*(\mathbf{r}') d\mathbf{r} d\mathbf{r}' \Bigg] \delta P_{rs}(\omega) \qquad\text{(413)}
```

在中括号中，所有的波函数和核都已经配对完毕，它是一个涉及到四个轨道的双重空间积分。我们把它叫做**耦合矩阵元** $`K_{pq, rs}`$：

```math
K_{pq, rs} = \int \int \phi_p^*(\mathbf{r}) \phi_q(\mathbf{r}) f_{Hxc}(\mathbf{r}, \mathbf{r}') \phi_r(\mathbf{r}') \phi_s^*(\mathbf{r}') d\mathbf{r} d\mathbf{r}' \qquad\text{(414)}
```

因此，式（410）变为了：

```math
\delta v_{KS, pq}(\omega) = \delta v_{\text{ext}, pq}(\omega) + \sum_{rs} K_{pq, rs}(\omega) \delta P_{rs}(\omega) \qquad\text{(415)}
```

> **说明：**
>
> - 在 $`K_{pq, rs}`$ 中，出现了四个轨道，或者叫双电子积分。我们把它们从右往左分成两组来看：
>
> - $`\phi_r(\mathbf{r}') \phi_s^*(\mathbf{r}')`$ 这一项中存在轨道 $`r`$ 和 $`s`$，它代表了原本一个在轨道 $`r`$ 上的电子，开始往轨道 $`s`$ 跃迁（这个和我们之前二次量子化中推导的产生湮灭算符类似），这种跃迁导致了空间 $`\mathbf{r}'`$ 处的电荷震荡。
>
> - $`\phi_p^*(\mathbf{r}) \phi_q(\mathbf{r})`$ 这一项中同样是跃迁，但是是在空间 $`\mathbf{r}`$ 处，从轨道 $`p`$ 跳到轨道 $`q`$。
>
> - $`f_{Hxc}`$ 传递震荡，它代表了，空间 $`\mathbf{r}'`$ 处 $`(r \to s)`$ 跃迁导致的的电荷振荡，会产生一个不断变化的电场和量子排斥场，这个力场通过 $`f_{Hxc}`$ 传播到了空间 $`\mathbf{r}`$ 处，空间 $`\mathbf{r}`$ 处的 $`(p \to q)`$ 跃迁感受到了这个力场的推拉，从而改变了自己跃迁的难度（动力或者阻力）。
>
> - 我们把这个项叫做回声项，意思是这是由于微扰的外势导致的电子密度的变化引起的跃迁轨道之内在的关联。

对于式（415）来说，我们施加了一个外场 $`\delta v_{ext}`$，但是我们需要在这时候把施加的外场撤回，即令 $`\delta v_{ext} = 0`$。

在外场作用完以后，即使撤掉外场，材料内部依然会出现持续的集体震荡，因此即使我们去掉外场，$`\delta P \neq 0`$ 。因为回声项代表了系统内部固有的恢复力，而不是外界的推力。

因此，我们去掉外场以后，系统内部的驱动力只剩下了内部的耦合 $`\sum K \delta P`$：

```math
\delta v_{KS, pq} = \sum_{rs} K_{pq, rs} \delta P_{rs} \qquad\text{(416)}
```

我们还有式（406），即响应方程，我们就能得到完全由密度矩阵和耦合矩阵 K 组成的方程：

```math
\omega \delta P_{pq} = (\epsilon_p - \epsilon_q)\delta P_{pq} + (f_q - f_p) \sum_{rs} K_{pq, rs} \delta P_{rs} \qquad\text{(417)}
```

尽管上式的求和是对全轨道求和，但是我们前面说明过，仅有占据轨道-虚轨道和虚轨道-占据轨道这两个通道的值不为 0，我们定义前向激发和去激发：

```math
X_{jb} \equiv \delta P_{bj} \qquad\text{(418)}
```

```math
Y_{jb} \equiv \delta P_{jb} \qquad\text{(419)}
```

其中，$`b`$ 是虚轨道，$`j`$ 是占据轨道，因此，式（417）中的求和项可以被进一步压缩：

```math
\sum_{rs} K_{pq, rs} \delta P_{rs} = \sum_{jb} \big[ K_{pq, bj} \delta P_{bj} + K_{pq, jb} \delta P_{jb} \big] \qquad\text{(420)}
```

我们直接替换成 $`X`$ 和 $`Y`$：

```math
\sum_{rs} K_{pq, rs} \delta P_{rs} = \sum_{jb} \big[ K_{pq, bj} X_{jb} + K_{pq, jb} Y_{jb} \big] \qquad\text{(421)}
```

1. 对于前向激发，必须令行标 $`p = a`$（虚），列标 $`q = i`$（占），此时能量差 $`(\epsilon_p - \epsilon_q) \implies (\epsilon_a - \epsilon_i)`$，占据权重为 $`(f_q - f_p) = (f_i - f_a) = 1`$，因此：

```math
\omega \delta P_{ai} = (\epsilon_a - \epsilon_i) \delta P_{ai} + (+1) \sum_{jb} \big[ K_{ai, bj} X_{jb} + K_{ai, jb} Y_{jb} \big] \qquad\text{(422)}
```

把 $`X_{jb} \equiv \delta P_{bj}`$ 代入：

```math
\omega X_{ia} = (\epsilon_a - \epsilon_i) X_{ia} + \sum_{jb} \big[ K_{ai, bj} X_{jb} + K_{ai, jb} Y_{jb} \big] \qquad\text{(423)}
```

2. 对于去激发，我们做相同处理，能量差：$`(\epsilon_p - \epsilon_q) \implies (\epsilon_i - \epsilon_a)`$，占据权重为-1：

```math
\omega \delta P_{ia} = (\epsilon_i - \epsilon_a) \delta P_{ia} + (-1) \sum_{jb} \big[ K_{ia, bj} X_{jb} + K_{ia, jb} Y_{jb} \big] \qquad\text{(424)}
```

把 $`Y_{jb} \equiv \delta P_{jb}`$ 代入：

```math
\omega Y_{ia} = (\epsilon_i - \epsilon_a) Y_{ia} - \sum_{jb} \big[ K_{ia, bj} X_{jb} + K_{ia, jb} Y_{jb} \big] \qquad\text{(425)}
```

为了保持方程对齐，一般会把式（425）乘以一个-1：

```math
-\omega Y_{ia} = (\epsilon_a - \epsilon_i) Y_{ia} + \sum_{jb} \big[ K_{ia, bj} X_{jb} + K_{ia, jb} Y_{jb} \big] \qquad\text{(426)}
```

> **说明：**
>
> - 我们来看其中前向激发这一项，我们发现，对于 $`X_{ia}`$ 和 $`Y_{ia}`$ 来说，二者都是无量纲的，而最前面的 $`\omega`$ 和 $`(\epsilon_a - \epsilon_i)`$ 都是能量，那么矩阵元 $`K`$ 必然具有能量的量纲，我们用能量的视角翻译一下它：
>
> ```math
> \underbrace{\omega X_{ia}}_{\text{真实激子的总能量}} = \underbrace{(\epsilon_a - \epsilon_i) X_{ia}}_{\text{孤立轨道的固有能量}} + \underbrace{\sum_{jb} K_{ai, bj} X_{jb}}_{\text{其他前向跃迁施加的相互作用能}} + \underbrace{\sum_{jb} K_{ai, jb} Y_{jb}}_{\text{其他去激发施加的相互作用能}} \qquad\text{(427)}
> ```
>
> - 严格来说，左边 $`\omega`$ 是真实激子的总激发能，$`X_{ia}`$ 是 $`ia`$ 这个特定跃迁通道在激子中的权重，或者叫做振幅。因此左边严格的物理意义是：激子的全局总激发能 $`\omega`$，分配到 $`ia`$ 这个特定跃迁通道上的分量是多少。

对于前向激发，我们把所有的 $`X`$ 放在一起，然后把前面的系数给他命个名 $`A`$，叫他共振矩阵：

```math
\mathbf{A}_{ia, jb} = \delta_{ij}\delta_{ab}(\epsilon_a - \epsilon_i) + K_{ai, bj} \qquad\text{(428)}
```

它代表了，前向激发自身的轨道能量和不同前向激发轨道之间的扰动。

> **说明：**
>
> - 我们规定，矩阵 $`\mathbf{A}`$ 的第 $`ia`$ 行、第 $`jb`$ 列的那个单一元素是右边那一堆，因此右边的 $`K`$ 前面的求和符号并没有消失，而是换了个写法，类似于：
>
> ```math
> (\mathbf{A} \mathbf{X})_{ia} = \sum_{jb} \mathbf{A}_{ia, jb} X_{jb} \qquad\text{(429)}
> ```
>
> - 而 $`(\epsilon_a - \epsilon_i)`$ 前面必须有 $`\delta_{ij}\delta_{ab}`$，它代表了单粒子能隙，代表了电子在没有任何其他人干扰时，孤立地从轨道 $`i`$ 跳到轨道 $`a`$ 所需的固有能量。

对于去激发，我们同样定义反共振矩阵 $`B`$：

```math
\mathbf{B}_{ia, jb} = K_{ai, jb} \qquad\text{(430)}
```

它代表了前向激发和去激发之间的多体量子干涉，就是我们之前考虑的量子涨落引起的。如果我们考虑的电子相关性较弱，B 可以直接砍掉，这就是 Tamm-Dancoff 近似 （TDA），如果是高度离域的共轭体系，或者研究的等离激元共振，基态的量子涨落极其剧烈，此时 B 不能忽视。

这时，前向激发方程可以写成：

```math
\mathbf{A} \mathbf{X} + \mathbf{B} \mathbf{Y} = \omega \mathbf{X} \qquad\text{(431)}
```

去激发则可以写成：

```math
\mathbf{B}^* \mathbf{X} + \mathbf{A}^* \mathbf{Y} = -\omega \mathbf{Y} \qquad\text{(432)}
```

现在，我们把上面两个矩阵方程上下拼在一起，写成一个巨大的分块矩阵方程：

```math
\begin{pmatrix}
\mathbf{A} & \mathbf{B} \\
\mathbf{B}^* & \mathbf{A}^*
\end{pmatrix}
\begin{pmatrix}
\mathbf{X} \\
\mathbf{Y}
\end{pmatrix} =
\omega
\begin{pmatrix}
\mathbf{1} & \mathbf{0} \\
\mathbf{0} & -\mathbf{1}
\end{pmatrix}
\begin{pmatrix}
\mathbf{X} \\
\mathbf{Y}
\end{pmatrix} \qquad\text{(433)}
```

这就是我们最终得到的**Casida 方程**。

> **说明：**
>
> - 这个方程右边有一个度规矩阵：$`\begin{pmatrix} \mathbf{1} & \mathbf{0} \\ \mathbf{0} & -\mathbf{1} \end{pmatrix}`$。它会导致方程的特征向量会成对出现，如果算出一个激发能是 $`\omega`$，那必然还会有一个数学解是 $`-\omega`$。这对应了物理上的吸收一个光子 $`\omega`$ 和发射一个光子 $`\omega`$。
>
> - 计算 $`\mathbf{B}`$ 矩阵非常耗时，我们采用上面说的 TDA，那么 Casida 方程会瞬间坍缩成：
>
> ```math
> \mathbf{A} \mathbf{X} = \omega \mathbf{X} \qquad\text{(434)}
> ```
>
> - 这是最简单，最标准的厄密矩阵本征值方程。

我们求解 Casida 方程，可以得到一系列离散的特征值 $`\omega_1, \omega_2, \omega_3 \dots`$，这些特征值代表了垂直激发能，每一个 $`\omega_I`$ 都对应着体系从基态 $`S_0`$ 跃迁到第 $`I`$ 个单重激发态（$`S_1, S_2 \dots`$）所需的能量。

如果把这些 $`\omega_I`$ 换算成波长或者 eV，这就是吸收光谱上的一个个尖峰位置。

而我们想看某个峰多高，就需要求解出振幅 $`X`$ 和 $`Y`$，然后结合偶极算符 $`\hat{\mathbf{r}}`$，计算出体系在基 $`G`$ 和第 $`I`$ 个激发态之间的跃迁偶极矩（Transition Dipole Moment, $`\mu_{GI}`$）：

```math
\mu_{GI} = \sum_{ia} (X_{ia} + Y_{ia}) \langle \phi_i | \hat{\mathbf{r}} | \phi_a \rangle \qquad\text{(435)}
```

有了跃迁偶极矩就能获得振子强度（Oscillator Strength, $`f`$）：$`f_I \propto \omega_I |\mu_{0I}|^2`$，它决定了吸收光谱的峰高。

并且通过爱因斯坦自发辐射系数，跃迁偶极矩可以直接用来计算激发态发光（荧光）的速率。

#### 构建激子多体波函数基底

通过求解 Casida 方程，我们可以得到振幅 $`X`$ 和 $`Y`$。但是我们想看的是激子的动力学过程，即激子如何在不同激子态之间跃迁，因此我们必须把它们还原成真实的物理波函数 。

按照 **Casida 指认假设（assignment ansatz）**，第 $`I`$ 个激发态的多体波函数 $`\Phi_I`$ 可以写成大量单粒子跃迁（从占据态 $`i`$ 到虚态 $`a`$）的线性组合 ：

```math
\Phi_I = \sum_{ia\sigma} Z_{I,ia} \hat{a}_{a\sigma}^\dagger \hat{a}_{i\sigma} \Phi_0 \qquad\text{(436)}
```

> **说明：**
>
> - 我们在二次量子化中推导过，可以把多体波函数 $`\Phi_I`$ 表示成：$`\hat{a}_{a\sigma}^\dagger \hat{a}_{i\sigma} \Phi_0`$。
>
> - 其中，$`\Phi_0`$ 是体系的基态波函数，前面是产生和湮灭算符，它表示了一个电子发生了一次 $`i \to a`$ 跃迁。
>
> - 然而，我们之前讨论过，真实的激子态是很多个跃迁通道的叠加，因此，我们把第 $`I`$ 个激发态的多体波函数 $`\Phi_I`$ 写成所有这些单激发电子态的线性组合：
>
> ```math
> \Phi_I = \sum_{ia\sigma} Z_{I,ia} (\hat{a}_{a\sigma}^\dagger \hat{a}_{i\sigma} \Phi_0) = \sum_{ia\sigma} Z_{I,ia} \Phi_{i \to a} \qquad\text{(437)}
> ```
>
> - 其中，$`Z_{I,ia}`$ 就是权重，每一个跃迁通道在总的激发态中占了多少
>
> - Casida 通过严密的数学推导发现，如果要让这个造出来的激子波函数 $`\Phi_I`$ 能够产生和严格 TDDFT 完全相同的跃迁密度和振子强度，展开系数必须严格按照以下公式构造：
>
> ```math
> Z_{I,ia} = \frac{X_{I,ia} + Y_{I,ia}}{\sqrt{\omega_I}} \qquad\text{(438)}
> ```
>
> - 上式中，分子是真实的贡献，即前向激发和去激发的贡献，分母除以一个 $`\sqrt{\omega_I}`$ 为了满足归一化条件

#### 类 FSSH 含时演化

类似前面 FSSH 推导，我们把体系真实的波函数 $`\Psi(t)`$ 展开在一套随时间变换的绝热基底 $`\Phi_I[\mathbf{R}(t)]`$ 上：

```math
\Psi(t) = \sum_I C_I(t) \Phi_I[\mathbf{R}(t)] \qquad\text{(439)}
```

> **注意：**
>
> - 在这里，我们还是用绝热近似，认为原子核不动而去解电子的多体波函数，电子波函数仅仅是通过原子的坐标 $`\mathbf{R}`$ 来间接地感受时间 $`t`$，因此我们的这组基底是绝热的。
>
> - 为了偷懒，我把含时基底整体写成 $`\Phi_K(t)`$。

接下来就和 FSSH 一样，我们代入含时薛定谔方程，然后得到系数随时间的演化就可以，含时薛定谔方程写作：

```math
i\hbar \frac{\partial \Psi}{\partial t} = \hat{H} \Psi \qquad\text{(440)}
```

代入式（439）

```math
i\hbar \frac{\partial \Psi(t)}{\partial t} = i\hbar \frac{\partial}{\partial t} \left[ \sum_K C_K(t) \Phi_K(t) \right] \qquad\text{(441)}
```

提出求和符号：

```math
i\hbar \frac{\partial \Psi(t)}{\partial t} = i\hbar \sum_K \left[ \frac{\partial}{\partial t} \Big( C_K(t) \cdot \Phi_K(t) \Big) \right] \qquad\text{(442)}
```

根据求导法则 $`(uv)' = u'v + uv'`$，我们把式子展开：

```math
\frac{\partial}{\partial t} \Big( C_K(t) \cdot \Phi_K(t) \Big) = \left( \frac{\partial C_K(t)}{\partial t} \right) \Phi_K(t) + C_K(t) \left( \frac{\partial \Phi_K(t)}{\partial t} \right) \qquad\text{(443)}
```

为了简写，令 $`\dot{C}_K \equiv \frac{\partial C_K}{\partial t}`$：

```math
i\hbar \frac{\partial \Psi}{\partial t} = i\hbar \sum_K \Big( \dot{C}_K \Phi_K + C_K \frac{\partial \Phi_K}{\partial t} \Big) \qquad\text{(444)}
```

由于我们选择的是绝热基，因此 $`\Phi_K`$ 是当前时刻哈密顿量的本征态，所以 $`\hat{H} \Phi_K = \varepsilon_K \Phi_K`$，这时候 $`\varepsilon_K`$ 就是激子能量 $`\omega_K`$：

```math
\hat{H}\Psi = \hat{H} \left( \sum_K C_K \Phi_K \right) = \hat{H} \left( \sum_K C_K \Phi_K \right) \qquad\text{(445)}
```

哈密顿量 $`\hat{H}`$ 只对空间坐标产生作用，因此越过求和和 $`C_K`$。然后由于选择的绝热基，因此有本征值方程：

```math
\hat{H} \Phi_K = \varepsilon_K \Phi_K \qquad\text{(446)}
```

代入式（445）可得：

```math
\hat{H} \Psi = \sum_K C_K \varepsilon_K \Phi_K \qquad\text{(447)}
```

我们连接上式和式（444）：

```math
i\hbar \sum_K \Big( \dot{C}_K \Phi_K + C_K \frac{\partial \Phi_K}{\partial t} \Big) = \sum_K C_K \varepsilon_K \Phi_K \qquad\text{(448)}
```

并且左乘一个基底态 $`\langle \Phi_J |`$，利用正交归一 $`\langle \Phi_J | \Phi_K \rangle = \delta_{JK}`$ 可以得到：

```math
i\hbar \Big[ \dot{C}_J + \sum_K C_K \langle \Phi_J | \frac{\partial \Phi_K}{\partial t} \rangle \Big] = \varepsilon_J C_J \qquad\text{(449)}
```

对于所有的 $`\delta_{JK}`$ 来说，只有 $`J = K`$ 的项能够存活下来，变成 1。

式（449）中，我们就得到了**多体非绝热耦合矩阵元** $`\langle \Phi_J | \frac{\partial}{\partial t} | \Phi_K \rangle`$，我们定义为 $`D_{JK}`$。因此，上式可以替换为：

```math
i\hbar \dot{C}_J + i\hbar \sum_K C_K D_{JK} = \varepsilon_J C_J \qquad\text{(450)}
```

移项：

```math
i\hbar \dot{C}_J = \varepsilon_J C_J - i\hbar \sum_K C_K D_{JK} \qquad\text{(451)}
```

我们之前使用 $`\delta_{JK}`$ 塌缩了求和符号，即：$`\sum_K C_K \varepsilon_K \delta_{JK} \implies \varepsilon_J C_J`$，为了好看，我们还原回去：

```math
i\hbar \frac{\partial C_J(t)}{\partial t} = \sum_K C_K(t) \Big( \varepsilon_K \delta_{JK} - i\hbar D_{JK} \Big) \qquad\text{(452)}
```

#### 多体非绝热耦合的单粒子表象

我们现在有多体的非绝热耦合：
```math
\langle \Phi_J | \frac{\partial}{\partial t} | \Phi_K \rangle \qquad\text{(453)}
```

但是我们只能通过单粒子表象计算，因此我们需要把多体非绝热耦合拆解能用单粒子表示的非绝热耦合。

根据**Casida 指认假设**，我们有式（436）：$`\Phi_K = \sum_{jb} Z_{K,jb} \Phi_{jb}`$，我们代入多体非绝热耦合右边：

```math
\frac{\partial \Phi_K}{\partial t} = \sum_{jb} \dot{Z}_{K,jb} \Phi_{jb} + \sum_{jb} Z_{K,jb} \frac{\partial \Phi_{jb}}{\partial t} \qquad\text{(454)}
```

在上式中，我们同样代入左矢，依然有 Casida 指认假设得到：$`\langle \Phi_J | = \sum_{ia} Z_{J,ia}^* \langle \Phi_{ia} |`$，其中，单激发组态之间是正交的（$`\langle \Phi_{ia} | \Phi_{jb} \rangle = \delta_{ij}\delta_{ab}`$），可得右边第一项为：

```math
\sum_{ia} Z_{J,ia}^* \dot{Z}_{K,ia} \qquad\text{(455)}
```

但是第二项较为复杂，我们需要根据之前推导的二次量子化将其拆开。

对于从 $`j \to b`$ 激发的单激发组态，我们可以写出其二次量子化表示：

```math
|\Phi_{jb}\rangle = \hat{a}_{b}^\dagger \hat{a}_{j} |\Phi_0\rangle \qquad\text{(456)}
```

上式的物理含义前面已经推导过，这里不再赘述。

接下来我们计算其时间导数：$`\frac{\partial}{\partial t} \Big( \hat{a}_{b}^\dagger \hat{a}_{j} |\Phi_0\rangle \Big)`$，这是三个项相乘，根据求导法则，求导需要作用在每个项，因此需要写作：

```math
\frac{\partial}{\partial t} |\Phi_{jb}\rangle = \underbrace{(\partial_t \hat{a}_{b}^\dagger) \hat{a}_{j} |\Phi_0\rangle}_{\text{项 A}} + \underbrace{\hat{a}_{b}^\dagger (\partial_t \hat{a}_{j}) |\Phi_0\rangle}_{\text{项 B}} + \underbrace{\hat{a}_{b}^\dagger \hat{a}_{j} (\partial_t |\Phi_0\rangle)}_{\text{项 C}} \qquad\text{(457)}
```

> **说明：**
>
> - 我们选择升算符，写出其定义：
>
> ```math
> \hat{a}_{b}^\dagger = \int \phi_{b}(\mathbf{r}, t) \hat{\psi}^\dagger(\mathbf{r}) d\mathbf{r} \qquad\text{(458)}
> ```
>
> - 上式积分号里的 $`\hat{\psi}^\dagger(\mathbf{r})`$ 是常数算符，因此求导算符可以直接穿过，作用在空间波函数 $`\phi_{b}(\mathbf{r}, t)`$ 上，因此，在式（457）中，我们不能把算符的求导跳过。
>
> ```math
> \frac{\partial}{\partial t} \hat{a}_{b}^\dagger = \int \left( \frac{\partial \phi_{b}(\mathbf{r}, t)}{\partial t} \right) \hat{\psi}^\dagger(\mathbf{r}) d\mathbf{r} \qquad\text{(459)}
> ```

上式中波函数是随时间变化的，为了回到 KS 轨道表象，我们需要再把 $`\frac{\partial \phi_{b}}{\partial t}`$ 使用 $`\phi_q`$ 展开：

```math
\frac{\partial \phi_{b}}{\partial t} = \sum_q \langle \phi_q | \frac{\partial \phi_{b}}{\partial t} \rangle \phi_q = \sum_q d_{qb} \phi_q \qquad\text{(460)}
```

上式中，我们使用正交归一的 KS 轨道 $`\phi_q`$，构造了一个单位算符 $`\hat{I} = \sum_q |\phi_q\rangle \langle \phi_q|`$，作用在了 $`|\frac{\partial \phi_{b}}{\partial t}\rangle`$ 上面：

```math
\left| \frac{\partial \phi_{b}}{\partial t} \right\rangle = \hat{I} \left| \frac{\partial \phi_{b}}{\partial t} \right\rangle \qquad\text{(461)}
```

代入单位算符的展开式：

```math
\left| \frac{\partial \phi_{b}}{\partial t} \right\rangle = \sum_q \langle \phi_q | \frac{\partial \phi_{b}}{\partial t} \rangle |\phi_q\rangle \qquad\text{(462)}
```

其中，内积 $`\langle \phi_q | \frac{\partial \phi_{b}}{\partial t} \rangle`$ 就是**单粒子表象下的非绝热耦合** $`d_{qb}`$。

因此，任意的上升算符的时间导数我们可以写作：

```math
\partial_t \hat{a}_p^\dagger = \sum_q \langle \phi_q | \frac{\partial}{\partial t} | \phi_p \rangle \hat{a}_q^\dagger \equiv \sum_q d_{qp} \hat{a}_q^\dagger \qquad\text{(463)}
```

> **说明：**
>
> - 上面的推导中，我们设置了一个固定的时刻 $`t`$，在这个时刻体系所有的 KS 轨道（$`\phi_1, \phi_2, \dots, \phi_q, \dots, \phi_{b}, \dots`$）构成了一套正交归一的基底，彼此之间相互独立不能相互表示。
>
> - 我们把 $`\frac{\partial \phi_{b}}{\partial t}`$ 使用 $`\phi_q`$ 展开是因为 $`\frac{\partial \phi_{b}}{\partial t}`$ 是一个全新的函数，这个函数可以被完备的 KS 表象线性组合。

> **注**：式（463） 是对任意轨道 $`p`$ 成立的**通用**关系，故 $`p,q`$ 取泛指。其中 $`q`$ 来自完备基的单位算符求和，本就遍历全部轨道（占据+虚），符合“$`p,q,r,s`$ 为泛指”的约定；投影到单激发组态后只有满足条件的 $`q`$ 存活（见下）。

> **例子：**
>
> - 三维坐标系中基底为 $`\hat{x}, \hat{y}, \hat{z}`$，他们之间是不能相互表示的。
>
> - 现在这个坐标系旋转起来，其中我们关心的 $`\hat{x}`$ 轴的端点产生了一个速度向量 $`\frac{d\hat{x}}{dt}`$，这个速度向量的方向不是沿着 $`\hat{x}`$ 自身，由于旋转，$`\hat{x}`$ 的速度方向实际上是指向 $`\hat{y}`$ 和 $`\hat{z}`$。
>
> - 我们把速度向量在 $`\hat{y}`$ 和 $`\hat{z}`$ 轴上投影：
>
> ```math
> \frac{d\hat{x}}{dt} = \omega_{yx} \hat{y} + \omega_{zx} \hat{z} \qquad\text{(464)}
> ```
>
> - 上式中的系数 $`\omega_{yx}`$ 就等于 $`\hat{y} \cdot \frac{d\hat{x}}{dt}`$，即非绝热耦合。

扯多了，我们继续回到式（457），对于第一项 A 来说，我们有：

```math
(\partial_t \hat{a}_{b}^\dagger) \hat{a}_{j} |\Phi_0\rangle = \left( \sum_q d_{qb} \hat{a}_q^\dagger \right) \hat{a}_{j} |\Phi_0\rangle = \sum_q d_{qb} (\hat{a}_q^\dagger \hat{a}_{j} |\Phi_0\rangle) \qquad\text{(465)}
```

其中，右边 $`\hat{a}_q^\dagger \hat{a}_{j} |\Phi_0\rangle`$ 是一个新的单激发组态 $`|\Phi_{jq}\rangle`$。

> **注意：**
>
> - 这里的 $`q`$ 必须是虚轨道。

然后我们使用左矢 $`\langle \Phi_{ia} |`$ 作用在 A 项：

```math
\sum_q d_{qb} \langle \Phi_{ia} | \Phi_{jq} \rangle \qquad\text{(466)}
```

其中，内积写作：$`\langle \Phi_{ia} | \Phi_{jq} \rangle = \delta_{ij} \delta_{aq}`$，代入上式中，求和号被塌缩，所有 $`q`$ 都被变成了 $`a`$：

```math
\langle \Phi_{ia} | (\partial_t \hat{a}_{b}^\dagger) \hat{a}_{j} |\Phi_0\rangle = d_{ab} \delta_{ij} \qquad\text{(467)}
```

它代表了空穴没动（$`\delta_{ij}`$），电子从虚轨道 $`b`$ 散射到了虚轨道 $`a`$。

同理第二项 B 可以写作如下：（具体过程相同，不再赘述）

```math
\langle \Phi_{ia} | \hat{a}_{b}^\dagger (\partial_t \hat{a}_{j}) |\Phi_0\rangle = d_{ij} \delta_{ab} \qquad\text{(468)}
```

第三项 C，我们单独写出：$`\hat{a}_{b}^\dagger \hat{a}_{j} (\partial_t |\Phi_0\rangle)`$，这项的 $`\partial_t |\Phi_0\rangle`$ 是一堆单激发组态的线性组合，而前面又作用了一项 $`\hat{a}_{b}^\dagger \hat{a}_{j}`$，表示挖了一个空穴，多了一个电子，单激发再经过一次单激发，变成了双激发组态。C 的本质是一个有 2 个电子跃迁的多体态。

然而我们作用的左矢 $`\langle \Phi_{ia} |`$ 是一个单激发组态。在量子力学中，单激发组态和双激发组态是正交的，因此相差电子数不同，内积为 0。因此 C 项对耦合没有贡献。

> **说明：**
>
> - 不仅是单激发和双激发正交，任何相差激发级数不同的态（如单激发与三激发、双激发与四激发），它们的内积均为 0。

因此，式（457）我们可以写成：

```math
\langle \Phi_{ia} | \frac{\partial \Phi_{jb}}{\partial t} \rangle = \delta_{ij}\, d_{ab} + \delta_{ab}\, d_{ij} \qquad\text{(469)}
```

右侧第一项为电子散射，第二项为空穴散射。

我们把上式代回式（454），就能得到**多体非绝热耦合的单粒子表象表示**：

```math
D_{JK} = \sum_{ia} Z_{J,ia}^* \dot{Z}_{K,ia} + \sum_{iab} Z_{J,ia}^* Z_{K,ib}\, d_{ab} + \sum_{ija} Z_{J,ia}^* Z_{K,ja}\, d_{ij} \qquad\text{(470)}
```

第一项是激子成分，这里没有任何单粒子耦合的成分，只有 Casida 展开系数 $`Z`$ 自身对时间的导数 $`\dot{Z}_{K,ia}`$，它代表跃迁通道 $`i \to a`$ 在激子 $`K`$ 中的权重。

第二项是电子散射成分，空穴的下标被固定，而电子下标从 $`b`$ 变成了 $`a`$，它代表了两个虚轨道之间的单粒子非绝热耦合。在这个跃迁通道中，电子从虚轨道 $`b`$ 跃迁到了虚轨道 $`a`$ 上，而留在价带的空穴 $`i`$ 在这个极短的瞬间保持静止。

第三项是空穴散射成分，同理，电子下标固定，空穴从占据轨道 $`j`$ 转移到了占据轨道 $`i`$，它代表了两个占据轨道之间的单粒子非绝热耦合。

## OT-SRSH 泛函（最优调控范围分离杂化泛函）

我们已经了解到了激子本身是一个激发的电子和留下的空穴通过库伦引力吸引形成的束缚态，那么我们需要计算准确的激子就需要看两件事：

1. 能不能算准电子跃迁的门槛，即带隙
2. 能不能算准电子空穴相互作用大小，即激子结合能

对于我们经常使用的 GGA （广义梯度近似）来说，严重低估了交换作用，导致对带隙预测偏低，并且激发电子后，缺乏电子和空穴之间库伦相互作用的描述，因此无法描述激子结合能。

而杂化泛函中，我们熟悉的 HSE06 杂化泛函则也无法描述激子，它的完整公式如下：

```math
E_{xc}^{\text{HSE06}} = \underbrace{a E_{x}^{\text{HF, SR}}(\omega) + (1-a) E_{x}^{\text{PBE, SR}}(\omega)}_{\text{短程交换 (SR)}} + \underbrace{E_{x}^{\text{PBE, LR}}(\omega)}_{\text{长程交换 (LR)}} + \underbrace{E_{c}^{\text{PBE}}}_{\text{全局关联}} \qquad\text{(471)}
```

我们可以看到，对于 HSE06来说，在短程部分是 Hartree-Fock 精确交换能和部分 PBE 交换能的混合比例。但是在长程部分，没有任何 HF 交换作用。因此 HSE06 描述长程相互作用和 GGA 完全一样。

在 TDDFT 的 Casida 方程中，电子和空穴之间的相互作用强度完全取决于泛函的交换关联核 $`f_{xc}`$，而交换关联核必须具有非局域的、随距离 $`1/r`$ 衰减的长程库仑吸引力，而只有 Hartree-Fock 交换才能提供这种非局域的吸引力，因此，HSE06 同样无法描述准确的激子效应。

而另外一个杂化泛函 PBE0，我们可以写出它的公式：

```math
E_{xc}^{\text{PBE0}} = \frac{1}{4} E_{x}^{\text{HF}} + \frac{3}{4} E_{x}^{\text{PBE}} + E_{c}^{\text{PBE}} \qquad\text{(472)}
```

可以看到，PBE0 并没有区分长程或者短程相互作用，而是有一个全局的25% HF 精确交换能。因此，PBE0 比前面提到的 GGA，HSE06 都要好一些，起码能够定性把激子束缚住。不过缺点是无法改变 25% 的这个值。

我们前面推导的 GW-BSE 能够给出真实的准粒子带隙，它不仅考虑了电子-空穴相互作用，还多考虑了与周围激发电子空穴对之间的复杂相互作用。但是由于 BSE 中同样引入近似，所以这部分也没那么精准，但也足够了。但是慢，算几千个 GW-BSE 明显不现实。

下面主要介绍吕刚老师引入的 OT-SRSH 杂化泛函，它把库伦算符 $`1/r`$ 拆成长程短程两部分：

```math
\frac{1}{r} = \underbrace{\frac{1-[\alpha+\beta \text{erf}(\gamma r)]}{r}}_{\text{短程 (SR)}} + \underbrace{\frac{\alpha+\beta \text{erf}(\gamma r)}{r}}_{\text{长程 (LR)}} \qquad\text{(473)}
```

两段用不同的交换来算，短程可以交给 GGA 解决，长程就需要精确的 HF 交换。$`\alpha`$ 定义了短程精确交换比例。$`\alpha + \beta`$ 则是长程精确交换比例。$`\gamma`$ 为范围分离参数，它决定了短程切换到长程的长度尺度。$`\text{erf}(\gamma r)`$ 是误差函数，电子距离很小趋近于0，距离很大趋近于1。

接下来，OT-SRSH 的交换关联能公式可以写为：

```math
E_{xc}^{\mathrm{RSH}} = \alpha E_{xx} + \beta E_{xx}^{\mathrm{LR}} + (1-\alpha)E_{\mathrm{KSx}} - \beta E_{\mathrm{KSx}}^{\mathrm{LR}} + E_{\mathrm{KSc}} \qquad\text{(474)}
```

> **说明：**
>
> - $`E_{\mathrm{KSc}}`$ 是纯粹的相关能，这里把全部的相关能交给了传统泛函，例如 PBE。
> - $`\alpha E_{xx}`$ 代表了全空间混入了多少比例的 Fock 精确交换能。
> - 因为前面讲过 PBE 无法描述长程库伦作用，因此用 $`-\beta E_{\mathrm{KSx}}^{\mathrm{LR}}`$ 扣除传统泛函的长程交换部分，然后用 $`+\beta E_{xx}^{\mathrm{LR}}`$ 把长程的 Fock 精确交换能给补了回来。

我们前面推导过，在真空中，两个电荷之间的库仑势就是最纯粹的 $`1/r`$。但是固体材料中充满了电子云，会削弱（或者叫做屏蔽）我们想看的两个电荷之间的相互作用。在极远处，真实库伦势严格渐近于 $`1/(\varepsilon_0 r)`$，$`\varepsilon_0`$ 是材料的宏观介电常数。

为了强制泛函在长程下表现出正确的物理渐近行为，OT-SRSH 引入了一个刚性的物理约束：

```math
\alpha + \beta = \varepsilon_0^{-1} \qquad\text{(475)}
```

如果我们做常规的杂化泛函计算，需要在每一个电子步中计算双电子积分的 Fork 精确交换积分：

```math
\iint \frac{\phi_i^*(\mathbf{r}) \phi_j^*(\mathbf{r}') \phi_j(\mathbf{r}) \phi_i(\mathbf{r}')}{|\mathbf{r} - \mathbf{r}'|} d\mathbf{r} d\mathbf{r}' \qquad\text{(476)}
```

这个双电子积分的计算量是随着体系电子数的四次方增长，它的时间复杂度是 $`O(N^4)`$，而普通的 PBE 泛函复杂度为 $`O(N^3)`$。

但是 OT-SRSH 中，并不进行常规的杂化泛函 SCF 计算，首先会使用其他泛函如 PBE 跑一个常规的 SCF，得到收敛的基态电子密度和未受微扰的 KS 轨道 $`\phi_i^{(0)}`$ 和能量 $`\varepsilon_i^{(0)}`$。

接下来，那部分及其耗时的双电子积分被视为微扰算符 $`\hat{H}'_{\text{Fock}}`$，利用微扰理论计算单词期望值：

```math
\varepsilon_i^{\text{OT-SRSH}} \approx \varepsilon_i^{(0)} + \langle \phi_i^{(0)} | \hat{H}'_{\text{Fock}} | \phi_i^{(0)} \rangle \qquad\text{(477)}
```

这样我们就获得了一阶修正的 RSH-KS 本征值和本征函数。

> **说明：**
>
> - 在绝大部分情况下，我们认为 PBE 算出来的波函数形状已经非常好了，它错的一般只有对应的能量本征值导致带隙低估。
>
> - 因此我们在做 RSH 或者 GW 计算时候可以直接使用 PBE 的波函数。

---

# 延伸阅读与原始文献

> **关于本节的说明**
>
> 以下文献由整理者补充，用于回溯正文所述方法的原始出处与进一步阅读。**它们不是正文的行内引用**——正文未做文献标注，条目与章节之间也不存在严格的一一对应关系，按主题分组仅供参考。
>
> 卷期页码经过核对，若与出版方记录有出入，以出版方记录为准。

## 一、二次量子化与多体理论（教材）

1. A. L. Fetter, J. D. Walecka, *Quantum Theory of Many-Particle Systems*, McGraw-Hill, 1971；Dover 重印, 2003.
2. H. Bruus, K. Flensberg, *Many-Body Quantum Theory in Condensed Matter Physics: An Introduction*, Oxford University Press, 2004.
3. G. D. Mahan, *Many-Particle Physics*, 3rd ed., Kluwer/Plenum, 2000.

## 二、激子的概念与早期理论

4. J. Frenkel, On the transformation of light into heat in solids. I, *Phys. Rev.* **37**, 17 (1931).
5. G. H. Wannier, The structure of electronic excitation levels in insulating crystals, *Phys. Rev.* **52**, 191 (1937).
6. R. J. Elliott, Intensity of optical absorption by excitons, *Phys. Rev.* **108**, 1384 (1957).
7. R. S. Knox, *Theory of Excitons* (Solid State Physics, Supplement 5), Academic Press, 1963.

## 三、Wannier 方程与激子的多体推导

8. L. J. Sham, T. M. Rice, Many-particle derivation of the effective-mass equation for the Wannier exciton, *Phys. Rev.* **144**, 708 (1966).
9. W. Hanke, L. J. Sham, Dielectric response in the Wannier representation: application to the optical spectrum of diamond, *Phys. Rev. B* **12**, 4501 (1975).
10. W. Hanke, L. J. Sham, Many-particle effects in the optical spectrum of a semiconductor, *Phys. Rev. B* **21**, 4656 (1980).

## 四、GW 近似与准粒子能带

11. L. Hedin, New method for calculating the one-particle Green's function with application to the electron-gas problem, *Phys. Rev.* **139**, A796 (1965).
12. M. S. Hybertsen, S. G. Louie, Electron correlation in semiconductors and insulators: band gaps and quasiparticle energies, *Phys. Rev. B* **34**, 5390 (1986).
13. F. Aryasetiawan, O. Gunnarsson, The GW method, *Rep. Prog. Phys.* **61**, 237 (1998).
14. G. Onida, L. Reining, A. Rubio, Electronic excitations: density-functional versus many-body Green's-function approaches, *Rev. Mod. Phys.* **74**, 601 (2002).

## 五、Bethe–Salpeter 方程与激子光谱

15. G. Strinati, Application of the Green's functions method to the study of the optical properties of semiconductors, *Riv. Nuovo Cimento* **11**, 1 (1988).
16. S. Albrecht, L. Reining, R. Del Sole, G. Onida, Ab initio calculation of excitonic effects in the optical spectra of semiconductors, *Phys. Rev. Lett.* **80**, 4510 (1998).
17. M. Rohlfing, S. G. Louie, Electron-hole excitations and optical spectra from first principles, *Phys. Rev. B* **62**, 4927 (2000).

## 六、含时密度泛函理论（RT- 与 LR-TDDFT）

18. E. Runge, E. K. U. Gross, Density-functional theory for time-dependent systems, *Phys. Rev. Lett.* **52**, 997 (1984).
19. M. E. Casida, Time-dependent density functional response theory for molecules, in *Recent Advances in Density Functional Methods, Part I*, World Scientific, 1995, p. 155.
20. M. Petersilka, U. J. Gossmann, E. K. U. Gross, Excitation energies from time-dependent density-functional theory, *Phys. Rev. Lett.* **76**, 1212 (1996).
21. K. Yabana, G. F. Bertsch, Time-dependent local-density approximation in real time, *Phys. Rev. B* **54**, 4484 (1996).
22. M. A. L. Marques, E. K. U. Gross, Time-dependent density functional theory, *Annu. Rev. Phys. Chem.* **55**, 427 (2004).
23. C. A. Ullrich, *Time-Dependent Density-Functional Theory: Concepts and Applications*, Oxford University Press, 2012.

## 七、最优调控范围分离杂化泛函（OT-SRSH）

24. T. Stein, H. Eisenberg, L. Kronik, R. Baer, Fundamental gaps in finite systems from eigenvalues of a generalized Kohn-Sham method, *Phys. Rev. Lett.* **105**, 266802 (2010).
25. L. Kronik, T. Stein, S. Refaely-Abramson, R. Baer, Excitation gaps of finite-sized systems from optimally tuned range-separated hybrid functionals, *J. Chem. Theory Comput.* **8**, 1515 (2012).
26. S. Refaely-Abramson, M. Jain, S. Sharifzadeh, J. B. Neaton, L. Kronik, Solid-state optical absorption from optimally tuned time-dependent range-separated hybrid density functional theory, *Phys. Rev. B* **92**, 081204 (2015).

---

> **免责说明**
>
> 本讲义为个人学习整理，非正式出版物。公式推导、符号约定与物理结论可能存在疏漏或笔误；文献条目虽经核对，仍可能与出版方记录存在细微出入。**任何引用、复现或据此开展的研究，请以原始文献与出版方记录为准。** 作者不对因使用本文内容导致的任何结果承担责任。发现错误欢迎在仓库提 Issue 指正。

[上一页](04-rt-tddft.md)　·　[总目录](../exciton-tddft.md#目录)
