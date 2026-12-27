# 实时含时密度泛函理论

[上一页](03-bse.md)　·　[总目录](../exciton-tddft.md#目录)　·　[下一页 · LR-TDDFT、OT-SRSH 与参考文献](05-lr-tddft.md)

## RT-TDDFT 与 LR-TDDFT

（按理来说这两个应该是大标题，比 Casida 要大，但是不知道放在哪好了）

在上式（284）中，我们可以将哈密顿量替换成 Kohn-Sham (KS) 单粒子哈密顿量：
```math
i \frac{\partial \mathbf{P}(t)}{\partial t} = [\mathbf{H}_{KS}(t), \mathbf{P}(t)] \qquad\text{(285)}
```
其中，KS 哈密顿量为：
```math
\mathbf{H}_{KS}(t) = -\frac{1}{2}\nabla^2 + v_{ext}(\mathbf{r}, t) + v_H[\rho](\mathbf{r}, t) + v_{xc}[\rho](\mathbf{r}, t) \qquad\text{(286)}
```

在量子力学中，哈密顿量 $`\mathbf{H}`$ 是固定的，$`\mathbf{P}`$ 随着 $`\mathbf{H}`$ 演化。
但是我们发现，如果将哈密顿量替换为 $`H_{KS}`$，$`H_{KS}`$ 本身包含了 Hartree 势和 XC 势，这导致了 $`\mathbf{H}_{KS}(t)`$ 本身就是密度矩阵 $`\mathbf{P}(t)`$ 的函数。因此，我们写出完整的 LvN 方程：
```math
i \frac{\partial \mathbf{P}(t)}{\partial t} = [\mathbf{H}_{KS}[\mathbf{P}(t)], \mathbf{P}(t)] \qquad\text{(287)}
```
可以看出，它自身隐式地依赖于当前的密度矩阵 $`\mathbf{P}(t)`$。

### RT-TDDFT

如果我们硬要去求这个方程，那也可以，这时我们走的是 RT-TDDFT。
由于方程是非线性的且含时，我们不能无法求出解析解。因此必须将时间切分成无数个极小的时间步长 $`\Delta t`$。
根据量子动力学基本假设，从 $`t`$ 时刻到 $`t+\Delta t`$ 时刻的演化，由一个幺正的时间演化算符 $`\mathbf{U}(t+\Delta t, t)`$ 驱动：
```math
\mathbf{P}(t+\Delta t) = \mathbf{U}(t+\Delta t, t) \mathbf{P}(t) \mathbf{U}^\dagger(t+\Delta t, t) \qquad\text{(288)}
```
在 KS 轨道表象下，可以写成：
```math
|\phi_i(t+\Delta t)\rangle = \mathbf{U}(t+\Delta t, t) |\phi_i(t)\rangle \qquad\text{(289)}
```

> **说明：**
>
> - 一个孤立的量子系统中，状态矢量 $`|\Psi(t)\rangle`$ 随时间的演化是确定性的，并且严格服从含时薛定谔方程：
>
> ```math
> i\hbar \frac{\partial}{\partial t}|\Psi(t)\rangle = \hat{H}(t) |\Psi(t)\rangle \qquad\text{(290)}
> ```
>
> - 这是一个一阶的线性微分方程，因此可以将某一时刻的解写成初始时刻的解乘以一个算符。我们将这个算符定义成时间演化算符 $`\mathbf{U}`$：
>
> ```math
> |\Psi(t+\Delta t)\rangle = \mathbf{U}(t+\Delta t, t) |\Psi(t)\rangle \qquad\text{(291)}
> ```
>
> - 我们将其代入薛定谔方程：
>
> ```math
> \frac{\partial}{\partial \tau} \Big[ \mathbf{U}(\tau, t) |\Psi(t)\rangle \Big] = -\frac{i}{\hbar} \hat{H}(\tau) \Big[ \mathbf{U}(\tau, t) |\Psi(t)\rangle \Big] \qquad\text{(292)}
> ```
>
> - 其中，我们把 $`\tau`$ 定义为从 $`t`$ 连续演化到 $`t+\Delta t`$。
>
> - 右矢 $`|\Psi(t)\rangle`$ 代表的是系统在最初始相当于 $`t = 0`$ 的定态，它与当前的演化时间 $`\tau`$ 毫无关系（因此 $`|\Psi(t)\rangle`$ 是一个常数矢量），所以左边的偏导数直接作用在算符 $`\mathbf{U}`$ 上：
>
> ```math
> \left[ \frac{\partial}{\partial \tau} \mathbf{U}(\tau, t) \right] |\Psi(t)\rangle = \left[ -\frac{i}{\hbar} \hat{H}(\tau) \mathbf{U}(\tau, t) \right] |\Psi(t)\rangle \qquad\text{(293)}
> ```
>
> - 两边算符都作用在初始量子态上，说明两边算符严格相等：
>
> ```math
> \frac{\partial}{\partial \tau} \mathbf{U}(\tau, t) = -\frac{i}{\hbar} \hat{H}(\tau) \mathbf{U}(\tau, t) \qquad\text{(294)}
> ```
>
> - 同时，如果演化时间为 0，那么这时的状态保持在初始量子态上，因此：
>
> ```math
> \mathbf{U}(t, t) = \mathbf{I} \quad (\text{单位算符}) \qquad\text{(295)}
> ```
>
> - 由于算符不能直接除以 $`\mathbf{U}`$ ，必须从右边同时乘以它的逆算符 $`\mathbf{U}^{-1}(\tau, t)`$ ，因为算符的顺序不能随意更换，因此式（294）可以写作：
>
> ```math
> \left( \frac{d\mathbf{U}(\tau, t)}{d\tau} \right) \mathbf{U}^{-1}(\tau, t) = -\frac{i}{\hbar} \hat{H} \mathbf{U}(\tau, t) \mathbf{U}^{-1}(\tau, t) \qquad\text{(296)}
> ```
>
> - 我们把时间微元乘到右边，并且代入单位算符可得：
>
> ```math
> \frac{1}{\mathbf{U}(\tau, t)} d\mathbf{U}(\tau, t) = -\frac{i}{\hbar} \hat{H} d\tau \qquad\text{(297)}
> ```
>
> - 现在我们从初状态的 $`\tau = t`$ 到末状态的 $`\tau = t + \Delta t`$ 进行积分：
>
> ```math
> \int_{\tau=t}^{\tau=t+\Delta t} \mathbf{U}^{-1}(\tau, t) d\mathbf{U}(\tau, t) = \int_{\tau=t}^{\tau=t+\Delta t} \left(-\frac{i}{\hbar} \hat{H}\right) d\tau \qquad\text{(298)}
> ```
>
> - 我们可得到左边的式子为：
>
> ```math
> \int_{t}^{t+\Delta t} \mathbf{U}^{-1}(\tau, t) d\mathbf{U}(\tau, t) = \Big[ \ln \mathbf{U}(\tau, t) \Big]_{t}^{t+\Delta t} = \ln \mathbf{U}(t+\Delta t, t) - \ln \mathbf{U}(t, t) \qquad\text{(299)}
> ```
>
> - 因此：
>
> ```math
> \ln \mathbf{U}(t+\Delta t, t) - \ln \mathbf{U}(t, t) = -\frac{i}{\hbar} \hat{H} \Delta t \qquad\text{(300)}
> ```
>
> - 代入初始条件 $`\mathbf{U}(t, t) = \mathbf{I}`$，且单位矩阵的对数 $`\ln \mathbf{I} = 0`$，并且取以自然常数 $`e`$ 为底的指数：
>
> ```math
> \mathbf{U}(t+\Delta t, t) = \exp\left( -\frac{i}{\hbar} \hat{H} \Delta t \right) \qquad\text{(301)}
> ```
>

为了保证数学上的二阶精度和严格的保迹性（电荷守恒）与幺正性，演化算符通常用 $`\Delta t`$ 的时间中点表示：

```math
\mathbf{U}(t+\Delta t, t) = \exp \left( -i \Delta t \cdot \mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right) \right) \qquad\text{(302)}
```

> **说明：**
>
> - KS 哈密顿量的完整表达式应该是：
> ```math
> \mathbf{H}(t) = \mathbf{T} + \mathbf{V}_{\text{ion}} + \mathbf{V}_H[\rho(t)] + \mathbf{V}_{xc}[\rho(t)] + \mathbf{V}_{\text{ext}}(t) \qquad\text{(303)}
> ```
>
> - 它包含了核势，hartree 势，交换关联等，而外场则显式是关联时间的函数。
>
> - 如果不含外场，则在 $`t=0`$ 时刻，哈密顿量可以写作：
>
> ```math
> \mathbf{H}_0 = \mathbf{T} + \mathbf{V}_{\text{ion}} + \mathbf{V}_H[\rho^{(0)}] + \mathbf{V}_{xc}[\rho^{(0)}] \qquad\text{(304)}
> ```

尽管 $`V_H`$ 和 $`V_{xc}`$ 是电子密度 $`\rho(t)`$ 的函数，且电子密度随时间变化，但是在绝对严格的纯电子系统（核固定不变）中，如果没有外场打破平衡，这些势会被冻结在基态，不会随时间发生任何变化。

在没有外场的情况下，在 $`t=0`$ 时刻，系统的哈密顿量可以写作如下形式：

```math
\mathbf{H}_0 = \mathbf{T} + \mathbf{V}_{\text{ion}} + \mathbf{V}_H[\rho^{(0)}] + \mathbf{V}_{xc}[\rho^{(0)}] \qquad\text{(305)}
```

此时基态的密度矩阵为 $`\mathbf{P}^{(0)}`$。

根据矩阵对角化性质，一个矩阵和它自己的本征态构建的密度矩阵，是严格对易的，即在 $`t=0`$ 时刻，二者满足：

```math
[\mathbf{H}_0, \mathbf{P}^{(0)}] = 0 \qquad\text{(306)}
```

> **说明：**
>
> - 我们在做完基态的自洽收敛后，得到了一个确定的 KS 哈密顿算符 $`\hat{h}_{\text{KS}}`$，本质是求解这个算符的本征值，即：
>
> ```math
> \hat{h}_{\text{KS}} | \phi_i \rangle = \epsilon_i | \phi_i \rangle \qquad\text{(307)}
> ```
>
> - 而 $`\{ | \phi_i \rangle \}`$ 是哈密顿算符的本征态（Kohn-Sham 轨道），它们构成了一组完整的、正交归一的基底，即满足 $`\langle \phi_i | \phi_j \rangle = \delta_{ij}`$。$`\epsilon_i`$ 是对应的轨道能量（本征值）。为了求解算符本征值，我们需要计算它的 $`A_{ij} = \langle i | \hat{A} | j \rangle`$，即：
>
> ```math
> H_{ij} = \langle \phi_i | \hat{h}_{\text{KS}} | \phi_j \rangle \qquad\text{(308)}
> ```
>
> - 我们把上式代入式（307），可得：
>
> ```math
> H_{ij} = \langle \phi_i | \epsilon_j | \phi_j \rangle = \epsilon_j \langle \phi_i | \phi_j \rangle = \epsilon_j \delta_{ij} \qquad\text{(309)}
> ```
>
> - 在它自己的本征轨道基底下，哈密顿量是一个完美的对角矩阵，对角线上是轨道能量，非对角元全是 0：
>
> ```math
> \mathbf{H}_0 = \begin{pmatrix} \epsilon_1 & 0 & 0 & \dots \\ 0 & \epsilon_2 & 0 & \dots \\ 0 & 0 & \epsilon_3 & \dots \\ \vdots & \vdots & \vdots & \ddots \end{pmatrix} \qquad\text{(310)}
> ```
>
> - 我们从上面式（263）可以得到，基态密度矩阵是由所有已占据的轨道组合而成（假设有 $`N`$ 个电子，占据了前 $`N`$ 个能量最低的轨道，不考虑自旋）：
>
> ```math
> \hat{P}^{(0)} = \sum_{k=1}^{N} | \phi_k \rangle \langle \phi_k | \qquad\text{(311)}
> ```
>
> - 同样，我们选择相同的完整的，正交归一的基底展开矩阵元：
>
> ```math
> P_{ij} = \langle \phi_i | \hat{P}^{(0)} | \phi_j \rangle = \langle \phi_i | \left( \sum_{k=1}^{N} | \phi_k \rangle \langle \phi_k | \right) | \phi_j \rangle = \sum_{k=1}^{N} \langle \phi_i | \phi_k \rangle \langle \phi_k | \phi_j \rangle \qquad\text{(312)}
> ```
>
> - 利用正交归一，可以得到：
>
> ```math
> P_{ij} = \sum_{k=1}^{N} \delta_{ik} \delta_{kj} \qquad\text{(313)}
> ```
>
> - 它代表着，如果 $`i = j`$ 且这个轨道是占据态的（$`i \le N`$），那么 $`P_{ii} = 1`$。如果 $`i = j`$ 但轨道属于未占据的虚轨道（$`i > N`$），那么 $`P_{ii} = 0`$。如果 $`i \neq j`$，由于 $`\delta`$ 函数，非对角元 $`P_{ij} = 0`$：
>
> ```math
> \mathbf{P}^{(0)} = \begin{pmatrix} 1 & 0 & \dots & 0 & \dots \\ 0 & 1 & \dots & 0 & \dots \\ \vdots & \vdots & \ddots & \vdots & \ddots \\ 0 & 0 & \dots & 0 & \dots \end{pmatrix} \qquad\text{(314)}
> ```
>
> - 接下来我们分别计算 $`(HP)_{ij}`$ 和 $`(PH)_{ij}`$：
>
> ```math
> \left(\mathbf{H}_0 \mathbf{P}^{(0)}\right)_{ij} = \sum_{m} H_{im} P_{mj} = \sum_{m} (\epsilon_i \delta_{im}) (n_j \delta_{mj}) = \epsilon_i n_j \delta_{ij} \qquad\text{(315)}
> ```
>
> - 其中， $`n_j`$ 代替前面的 0 或 1 占据数，只有 $`i = j`$ 时才不为 0。
>
> ```math
> \left(\mathbf{P}^{(0)} \mathbf{H}_0\right)_{ij} = \sum_{m} P_{im} H_{mj} = \sum_{m} (n_i \delta_{im}) (\epsilon_j \delta_{mj}) = n_i \epsilon_j \delta_{ij} \qquad\text{(316)}
> ```
>
> - 因此二者的值完全相同：
>
> ```math
> [\mathbf{H}_0, \mathbf{P}^{(0)}] \equiv \mathbf{H}_0 \mathbf{P}^{(0)} - \mathbf{P}^{(0)} \mathbf{H}_0 = \mathbf{0} \qquad\text{(317)}
> ```
>
> 证毕。

我们了解了二者是严格对易的，可以将式（306）代入 LvN 方程，即式（287）：

```math
i \frac{\partial \mathbf{P}(t)}{\partial t} = [\mathbf{H}_0, \mathbf{P}^{(0)}] = 0 \qquad\text{(318)}
```

密度矩阵的导数为 0，代表了在下一个时刻密度矩阵不会发生变化，即空间的电子密度不会发生变化，那么由它主导的 $`\mathbf{V}_H[\rho]`$ 和 $`\mathbf{V}_{xc}[\rho]`$ 将保持恒定。

这代表了，在没有外势 $`\mathbf{V}_{\text{ext}}`$ 打破的情况下，没有任何势会随时间改变。

但是，这并不意味着电子是完全静止的。在量子力学中，电子是弥散在全空间的概率波，当处于基态轨道时，虽然具有动能，但是它的概率密度是和时间无关的常数。这意味着虽然每时每刻电子都在动，但是整体的密度分布不会发生任何改变。

> **说明：**
>
> - 有一个例外是我们考虑原子核的运动，此时哪怕不加任何外场，哈密顿量也会随时间变化，而这时候并不是电子打破平衡，而是原子核。（非绝热动力学过程）
>
> - 此时原子核偏离平衡位置，不断振动，此时哈密顿量中的离子势变成了含时的项 $`\mathbf{V}_{\text{ion}}(t)`$，因为它开始随时间改变
>
> - $`\mathbf{V}_{\text{ion}}(t)`$ 的改变会导致 $`[\mathbf{H}, \mathbf{P}]`$ 不再是对易的，导致电子云 $`\rho(t)`$ 开始随着核位置改变而改变，最终导致 $`V_H(t)`$ 和 $`V_{xc}(t)`$ 也跟着含时变化。

我们现在重新考虑含时时候密度矩阵的时间演化过程。
首先我们需要构造一个 $`t=0`$ 时刻的密度矩阵，这时候需要求解定态 KS 方程，做一步基本的 SCF 得到单粒子轨道，并得到初始时刻的单粒子约化密度矩阵：

```math
\mathbf{P}(0) = \sum_{i} | \phi_i(0) \rangle \langle \phi_i(0) | \qquad\text{(319)}
```

接下来考虑 $`t > 0`$ 时刻，此时哈密顿量受到外场 $`V_{\text{ext}}(t)`$，即式（303）所描述，密度矩阵演化由 LvN 方程描述（$`\hbar = 1`$）：

```math
\frac{d \mathbf{P}(t)}{d t} = -i [\mathbf{H}_{\text{KS}}[\mathbf{P}(t), t], \mathbf{P}(t)] \qquad\text{(320)}
```

我们也可以通过式（288）写出密度矩阵随时间演化算符的传播：

```math
\mathbf{P}(t+\Delta t) = \mathbf{U}(t+\Delta t, t) \mathbf{P}(t) \mathbf{U}^\dagger(t+\Delta t, t) \qquad\text{(321)}
```

为了保证时间演化算符的幺正性和保迹性，我们一般将演化算符写作时间中点表示：

```math
\mathbf{U}(t+\Delta t, t) = \exp \left( -i \Delta t \cdot \mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right) \right) \qquad\text{(322)}
```

但是这样的话，就会出现一个问题，如果要演化到 $`t+\Delta t`$，要先知道时间 $`\frac{\Delta t}{2}`$ 中点的 $`\mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right)`$，而中点 $`\mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right)`$ 又依赖尚未算出的 $`\mathbf{P}(t+\Delta t)`$，因此对时间中点哈密顿量的不同处理分为几条路径。

#### 显式传播

为了追求速度，我们直接认为在阿秒量级下，中点哈密顿量可以近似由当前时刻 $`t`$ 的哈密顿量或前几步的外推直接代替。

首先，计算当前哈密顿量，即式（303）：

```math
\mathbf{H}(t) = \mathbf{T} + \mathbf{V}_{\text{ion}} + \mathbf{V}_H[\rho(t)] + \mathbf{V}_{xc}[\rho(t)] + \mathbf{V}_{\text{ext}}(t) \qquad\text{(323)}
```

将时间演化算符泰勒展开到 2 阶：

```math
\mathbf{U} \approx \mathbf{1} - i \Delta t \mathbf{H}_{\text{KS}}(t) - \frac{\Delta t^2}{2} \mathbf{H}_{\text{KS}}^2(t) \qquad\text{(324)}
```

直接算后面的密度矩阵：

```math
\mathbf{P}(t+\Delta t) = \mathbf{U} \mathbf{P}(t) \mathbf{U}^\dagger \qquad\text{(325)}
```

这种方法比较便宜，但是稳定性较差，需要很小的 $`\Delta t`$。

#### 半隐式传播

半隐式传播又叫 Predictor–Corrector，首先进行 Predictor，对 $`\mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right)`$ 近似，先对其进行不断演化，重构后重新用新的 $`\mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right)`$ 进行迭代。

首先是预测步（Predictor），就让中点的哈密顿量等于当前时刻的值，即 $`\mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right) = \mathbf{H}_{\text{KS}}(t)`$，临时演化到下一个密度的初猜值 $`\mathbf{P}^{(0)}(t+\Delta t)`$。

然后进入校正内循环（Corrector），用当前时刻和下一步的时刻密度，线性插值得到中点密度：

```math
\mathbf{P}\left(t + \frac{\Delta t}{2}\right) = \frac{\mathbf{P}(t) + \mathbf{P}^{(m)}(t+\Delta t)}{2} \qquad\text{(326)}
```

由中点密度重新计算中点哈密顿量 $`\mathbf{H}_{\text{KS}}\left(t + \frac{\Delta t}{2}\right)`$：

用更新滞后的哈密顿量重新计算更精确的 $`\mathbf{P}^{(m)}(t+\Delta t)`$，直到收敛（一般只需要 2-4 步）。

内层自洽结束，令 $`\mathbf{P}(t+\Delta t) = \mathbf{P}^{(m+1)}(t+\Delta t)`$，进行下一个阿秒时间点。

> **说明：**
>
> - 不论哪种传播方式，我们都是将时间演化算符泰勒展开，但是这样会导致演化算符不再是幺正的。如果我们仅保留一阶，那么演化算符模长平方为：$`\mathbf{1} + \mathbf{H}^2 \Delta t^2 > \mathbf{1}`$，这意味着每走一步，都会无中生有增加一点概率，最后会导致电子指数爆炸。因此一般也可以考虑 Crank–Nicolson 变换方法：
>
> ```math
> e^{-i\mathbf H \Delta t} \approx (\mathbf{1} + i \mathbf H \Delta t / 2)^{-1} (\mathbf{1} - i\mathbf H \Delta t / 2) \qquad\text{(327)}
> ```
>
> 在这里面，分子分母是互为共轭的，不论时间步长多大，算符的模严格为 1，幺正性守恒。但是代价是矩阵求逆复杂度很高，会导致计算资源消耗巨大。

#### RT-TDDFT 的可观测量

通过 RT-TDDFT，我们得到了 $`\mathbf{P}(t)`$，它包含了电子系统所有量子信息，**任何可观测量 $`\hat{O}`$ 的期望值都通过取迹得到**：

```math
\langle O(t)\rangle = \text{Tr}[\hat{O} \mathbf{P}(t)] \qquad\text{(328)}
```

> **说明：**
>
> - 对于纯态 $`|\Psi\rangle`$，某个物理量 $`\hat{O}`$ 的期望值可以写作：
>
> ```math
> \langle O \rangle = \langle \Psi | \hat{O} | \Psi \rangle \qquad\text{(329)}
> ```
>
> - 我们插入一个正交归一的完备基底：
>
> ```math
> \sum_i |i\rangle \langle i| = \hat{I} \quad (\text{单位算符}) \qquad\text{(330)}
> ```
>
> - 将单位算符代入式（329）：
>
> ```math
> \langle O \rangle = \langle \Psi | \hat{O} \left( \sum_i |i\rangle \langle i| \right) | \Psi \rangle \qquad\text{(331)}
> ```
>
> - 整理可得：
>
> ```math
> \langle O \rangle = \sum_i \langle \Psi | \hat{O} | i\rangle \langle i | \Psi \rangle \qquad\text{(332)}
> ```
>
> - 在上式中，$`\langle i | \Psi \rangle`$ 是一个复数，因此可以移动，移动后可以得到：
>
> ```math
> \langle O \rangle = \sum_i \langle i | \Psi \rangle \langle \Psi | \hat{O} | i \rangle \qquad\text{(333)}
> ```
>
> - 而 $`|\Psi \rangle \langle \Psi|`$ 是纯态的密度算符 $`\hat{P}`$，即：
>
> ```math
> \langle O \rangle = \sum_i \langle i | \hat{P} \hat{O} | i \rangle \qquad\text{(334)}
> ```
>
> - 在线性代数中，$`\sum_i \langle i | \hat{M} | i \rangle`$ 就是矩阵 $`\hat{M}`$ 对角线元素之和，也就是求迹（Trace）的严格定义（求迹可以调换顺序）：
>
> ```math
> \langle O \rangle = \text{Tr}[\hat{P} \hat{O}] = \text{Tr}[\hat{O} \hat{P}] \qquad\text{(335)}
> ```
>
> - 如果系统是混合态：
>
> ```math
> \hat{P} = \sum_k w_k |\Psi_k\rangle \langle \Psi_k| \qquad\text{(336)}
> ```
>
> - 测量 $`\hat{O}`$ 的总期望值，自然就是各个纯态期望值的经典概率加权平均：
>
> ```math
> \langle O \rangle = \sum_k w_k \langle \Psi_k | \hat{O} | \Psi_k \rangle \qquad\text{(337)}
> ```
>
> - 前面证明过纯态：$`\langle \Psi_k | \hat{O} | \Psi_k \rangle = \text{Tr}[\hat{O} |\Psi_k\rangle \langle \Psi_k|]`$，因此直接代入：
>
> ```math
> \langle O \rangle = \sum_k w_k \text{Tr}\left[\hat{O} |\Psi_k\rangle \langle \Psi_k|\right] \qquad\text{(338)}
> ```
>
> - 求迹是一个线性操作（可以把求和与常数提出来或放进去），把 $`\sum_k w_k`$ 放进迹运算里面：
>
> ```math
> \langle O \rangle = \text{Tr}\left[ \hat{O} \left( \sum_k w_k |\Psi_k\rangle \langle \Psi_k| \right) \right] \qquad\text{(339)}
> ```
>
> 方括号内就是混合态密度算符 $`\hat{P}`$：
>
> ```math
> \langle O \rangle = \text{Tr}[\hat{O} \mathbf{P}(t)] \qquad\text{(340)}
> ```

因此，RT-TDDFT 能算什么，等价于哪些算符 $`\hat{O}`$ 物理上有意义。

一、 电子结构性质（空间快照）

1. 含时电子密度 $`\rho(\mathbf{r}, t)`$

我们之前推导过，这也是密度矩阵最直接的输出：

```math
\rho(\mathbf{r}, t) = \sum_{p, q, \sigma} P_{pq\sigma}(t)\,\phi_{q\sigma}^*(\mathbf{r})\,\phi_{p\sigma}(\mathbf{r}) \qquad\text{(341)}
```

它可以直接可视化电子流动。例如电荷转移激发中“电子云从给体跑到受体”的实时动画，光激发后电子-空穴对的实空间分布，以及强场离化中电子被剥离原子的过程。

2. 含时电流密度 $`\mathbf{j}(\mathbf{r}, t)`$

电子运动产生电流（原子单位制）：

```math
\mathbf{j}(\mathbf{r}, t) = \frac{1}{2i}\sum_i \bigl[\phi_i^*(\mathbf{r}, t)\nabla\phi_i(\mathbf{r}, t) - \phi_i(\mathbf{r}, t)\nabla\phi_i^*(\mathbf{r}, t)\bigr] \qquad\text{(342)}
```

它可以研究光致电流，自旋流，磁化动力学，是计算非线性光学相应的核心量。

二、 光学性质

1. 含时偶极矩 $`\boldsymbol{\mu}(t)`$

```math
\boldsymbol{\mu}(t) = -\int \mathbf{r}\,\rho(\mathbf{r}, t)\,d\mathbf{r} \qquad\text{(343)}
```

它代表了 $`t`$ 时刻电子云在三维空间里的几何重心位置。

2. 吸收谱

通过施加 $`\delta`$-kick 极弱扰动 $`\mathbf{V}_{\text{ext}}(t) = -\kappa\,\hat{e}\cdot\mathbf{r}\,\delta(t)`$，追踪诱导偶极矩 $`\delta\boldsymbol{\mu}(t) = \boldsymbol{\mu}(t) - \boldsymbol{\mu}(0)`$，并做傅里叶变换：

```math
\alpha_{\alpha\beta}(\omega) = \frac{1}{\kappa}\int_0^\infty \delta\mu_\alpha(t)\,e^{i\omega t}\,e^{-\eta t}\,dt \qquad\text{(344)}
```

其中 $`\eta`$ 是控制谱线展宽的阻尼因子。由此得到光吸收截面：

```math
\sigma_{\text{abs}}(\omega) = \frac{4\pi\omega}{c}\,\text{Im}\bigl[\bar{\alpha}(\omega)\bigr], \qquad \bar{\alpha} = \frac{1}{3}\text{Tr}\,\alpha \qquad\text{(345)}
```

物理对应： 峰位 = 激发能 $`\Omega_S`$；峰高 $`\propto`$ 振子强度 $`f_S`$（与 LR-TDDFT 弱场极限一致）。

> **说明：**
>
> - 外场的形式如下：
>
> ```math
> \mathbf{V}_{\text{ext}}(t) = -\kappa\,\hat{e}\cdot\mathbf{r}\,\delta(t) \qquad\text{(346)}
> ```
>
> - $`\delta(t)`$（狄拉克 $`\delta`$ 函数）是一个在 $`t=0`$ 时刻无穷大、其他时刻全为 0，且积分面积为 1 的数学脉冲。$`\delta`$-kick 就是一个瞬时的扰动。
>
> - $`\delta`$ 函数的傅里叶变换是一个常数。这意味着，一个时间上无限短的 $`\delta`$ 脉冲，在频域上包含了所有从 0 到无穷大的频率，且各个频率的强度完全相等。所以，用 $`\delta`$-kick 相当于用“全频段白噪声”一次性均匀地“敲击”了体系的所有能级，瞬间激发了所有可能的跃迁。
>
> - 体系在 $`t = 0`$ 受到脉冲撞击后，外场瞬间消失。在 $`t > 0`$ 的时间里，电子云开始在惯性和内部库仑恢复力的作用下自由振荡。
>
> - 通过减去基态的静态偶极矩 $`\boldsymbol{\mu}(0)`$，只保留纯粹由外场诱导出来的信号 $`\delta\boldsymbol{\mu}(t)`$，这就是诱导偶极矩：
>
> ```math
> \delta\boldsymbol{\mu}(t) = \boldsymbol{\mu}(t) - \boldsymbol{\mu}(0) \qquad\text{(347)}
> ```
>
> - 把这个诱导偶极矩去做傅里叶变换：
>
> ```math
> \alpha_{\alpha\beta}(\omega) = \frac{1}{\kappa}\int_0^\infty \delta\mu_\alpha(t)\,e^{i\omega t}\,e^{-\eta t}\,dt \qquad\text{(348)}
> ```
>
> - $`\frac{1}{\kappa}`$ 是归一化系数，$`e^{i\omega t}`$ 是傅里叶变换核，用不同频率 $`\omega`$ 去跟电子的振荡信号 $`\delta\mu(t)`$ 对比。只有当扫描频率 $`\omega`$ 和电子自身的某一个共振频率完全吻合时，积分结果才会出现一个巨大的峰。$`e^{-\eta t}`$ 是人为加入的指数衰减，防止积分演化到无穷大，能让信号在模拟结束前平滑降到 0。
>
> - 通过提取吸收，可以得到不同的响应：
>
> ```math
> \sigma_{\text{abs}}(\omega) = \frac{4\pi\omega}{c}\,\text{Im}\bigl[\bar{\alpha}(\omega)\bigr] \qquad\text{(349)}
> ```
>
> - 对极化率张量的对角元求和再除以 3，得到的是各向同性平均：$`\bar{\alpha} = \frac{1}{3}\text{Tr}\,\alpha`$，这对应了无极化光吸收。
>
> - 在复数极化率中，实部代表的是色散（折射），虚部代表的是耗散（吸收）。虚部对应能量从光场真实地转移到了电子系统内部。

三、激发态投影

1. 多体激发态占据数 $`n_S(t)`$

将含时多体态投影到 LR-TDDFT 求解出的静态激发态 $`|S\rangle`$ 上：

```math
n_S(t) = |\langle S|\Psi(t)\rangle|^2 \qquad\text{(350)}
```

给出外场扰动后，体系处于每个激发态的概率。可直接用于模拟 Pump-Probe 实验中的激发态布居演化。

> **说明：**
>
> - 系统在极短的激光脉冲激发后，处于一个极其复杂的含时叠加态 $`|\Psi(t)\rangle`$。我们想知道的是在这个很复杂状态中，到底有多少成分属于某一个特定的静态激发态 $`|S\rangle`$（比如第一单重激发态 $`S_1`$）。
>
> - 对于没有外场情况下，体系哈密顿量为 $`\hat{H}_0`$，通过求解定态薛定谔方程，我们得到一组完备的正交归一的本征态集合 $`\{ |S\rangle \}`$，满足：$`\langle S | S' \rangle = \delta_{SS'}`$。$`|0\rangle`$ 是基态，$`|1\rangle, |2\rangle, \dots, |S\rangle, \dots`$ 是各个激发态。
>
> - 任意一个含时状态 $`|\Psi(t)\rangle`$ 都可以在这组完备的基底上展开：
>
> ```math
> |\Psi(t)\rangle = \sum_{S'} C_{S'}(t) |S'\rangle \qquad\text{(351)}
> ```
>
> - 复数系数 $`C_{S'}(t)`$ 就是在各个本征态上的概率幅。
>
> - 我们想要得到特定激发态 $`|S\rangle`$ 前面的那个系数 $`C_S(t)`$，左乘需要的激发态 $`\langle S|`$：
>
> ```math
> \langle S | \Psi(t)\rangle = \langle S | \left( \sum_{S'} C_{S'}(t) |S'\rangle \right) = \sum_{S'} C_{S'}(t) \langle S | S'\rangle = C_S(t) \qquad\text{(352)}
> ```
>
> - 我们利用正交归一得到了 $`C_{S'}(t)`$，而通过波恩统计解释，体系在 $`t`$ 时刻处于态 $`|S\rangle`$ 的概率（即多体激发态占据数 $`n_S(t)`$），等于该态概率幅的绝对值平方：
>
> ```math
> n_S(t) = |C_S(t)|^2 = |\langle S|\Psi(t)\rangle|^2 \qquad\text{(353)}
> ```
>
> - 上述推导在 FSSH 中有举例。

2. 单粒子轨道占据数 $`n_p(t)`$

投影到基态 KS 参考轨道 $`\phi_p^{(0)}`$（$`p`$ 为泛指，可为占据轨也可为虚轨；例如要看 LUMO 就取虚轨 $`a`$） 上：

```math
n_{p}(t) = \sum_{i} |\langle \phi_{p}^{(0)}|\phi_{i}(t)\rangle|^2\,f_{i} \qquad\text{(354)}
```

给出光激发后，哪些价带电子被打到了哪些导带轨道的直接图像。

> **说明：**
>
> - 如果我们不关心多体态，而是想看在这种激发下，有多少电子从基态轨道 $`\phi_H^{(0)}`$ 跃迁到了激发态轨道 $`\phi_L^{(0)}`$。
>
> - 而在这种情况下，单粒子轨道占据数 $`n_p(t)`$ 为：
>
> ```math
> n_{p}(t) = \sum_{i} |\langle \phi_{p}^{(0)}|\phi_{i}(t)\rangle|^2\,f_{i} \qquad\text{(355)}
> ```
>
> - 其中，$`|\phi_p^{(0)}\rangle`$ 是基底轨道，可以理解为某维度上的单位向量。$`|\phi_i(t)\rangle`$ 为含时演化轨道，它的空间是多维的，在 KS 轨道基底下可以写成多个 KS 轨道的叠加成的向量。$`f_i`$ 是初始的占据数，它代表了这个向量有多少个电子。
>
> - 因此，整个式子代表了，我们希望找到 $`|\phi_i(t)\rangle`$ 这个向量在单位向量 $`|\phi_p^{(0)}\rangle`$ 下的占据数，即某个单粒子轨道的占据数 $`n_p(t)`$。
>
> - 在 RT-TDDFT 中，演化的是无相互作用的 Kohn-Sham 体系，整个体系的状态由单粒子约化密度算符 $`\hat{P}(t)`$ 完全描述：
>
> ```math
> \hat{P}(t) = \sum_{i} f_{i} |\phi_{i}(t)\rangle \langle \phi_{i}(t)| \qquad\text{(356)}
> ```
>
> - 我们想知道，在某个 $`t`$ 时刻，有多少电子在 $`t=0`$ 时刻的第 $`p`$ 个基态轨道 $`|\phi_p^{(0)}\rangle`$ 上。因此我们需要一个特定轨道的粒子数投影算符：
>
> ```math
> \hat{O} = |\phi_{p}^{(0)}\rangle \langle \phi_{p}^{(0)}| \qquad\text{(357)}
> ```
>
> 根据式（328），可观测量期望值等于该算符与密度矩阵乘积的迹：
>
> ```math
> n_{p}(t) = \langle \hat{O} \rangle = \text{Tr}[\hat{O} \hat{P}(t)] = \text{Tr}\Big[ \big( |\phi_{p}^{(0)}\rangle \langle \phi_{p}^{(0)}| \big) \hat{P}(t) \Big] \qquad\text{(358)}
> ```
>
> 根据迹的循环不变性：$`\text{Tr}[ABC] = \text{Tr}[CAB] = \text{Tr}[BCA]`$，上式三个向量可以交换：
>
> ```math
> \text{Tr}\Big[ \langle \phi_{p}^{(0)}| \hat{P}(t) |\phi_{p}^{(0)}\rangle \Big] \qquad\text{(359)}
> ```
>
> 我们代入密度算符表达式：
>
> ```math
> n_{p}(t) = \langle \phi_{p}^{(0)} | \left( \sum_{i} f_{i} |\phi_{i}(t)\rangle \langle \phi_{i}(t)| \right) | \phi_{p}^{(0)} \rangle = \sum_{i} f_{i} \langle \phi_{p}^{(0)} | \phi_{i}(t)\rangle \langle \phi_{i}(t) | \phi_{p}^{(0)} \rangle \qquad\text{(360)}
> ```
>
> 根据狄拉克符号共轭转置，有 $`\langle \phi_{i}(t) | \phi_{p}^{(0)} \rangle = \left( \langle \phi_{p}^{(0)} | \phi_{i}(t)\rangle \right)^*`$，并且一个复数乘以它的复共轭等于它的绝对值平方（$`z \cdot z^* = |z|^2`$），因此我们可以写作：
>
> ```math
> \langle \phi_{p}^{(0)} | \phi_{i}(t)\rangle \left( \langle \phi_{p}^{(0)} | \phi_{i}(t)\rangle \right)^* = |\langle \phi_{p}^{(0)} | \phi_{i}(t)\rangle|^2 \qquad\text{(361)}
> ```
>
> 因此，最后我们能够得到单粒子轨道占据数：
>
> ```math
> n_{p}(t) = \sum_{i} f_{i} |\langle \phi_{p}^{(0)}|\phi_{i}(t)\rangle|^2 \qquad\text{(362)}
> ```

它代表了，在光场（或者外场）扰动下，原本有电子的占据轨道 $`|\phi_i(t)\rangle`$ 发生了电子跃迁，我们用某个参考轨道 $`|\phi_p^{(0)}\rangle`$（若关心激发，通常取虚轨道 $`a`$，如 LUMO）去做内积，内积的平方 $`|\langle \phi_p^{(0)}|\phi_i(t)\rangle|^2`$ 就是第 $`i`$ 个占据轨道里的电子跃迁到该参考轨道的概率，相加就是 $`t`$ 时刻该参考轨道（如 LUMO）上的真实电子总数。

[上一页](03-bse.md)　·　[总目录](../exciton-tddft.md#目录)　·　[下一页 · LR-TDDFT、OT-SRSH 与参考文献](05-lr-tddft.md)
