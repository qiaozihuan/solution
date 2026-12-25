省流：注意到第一个样例的答案 $2.546479089470=\frac{8}{\pi}$，故猜测答案为 $\frac{4L}{\pi}$，其中 $L$ 为凸包周长。

当只有两个点时，设线段长为 $L$，区间周长为 $2L$，则所求答案为线段旋转一周后在 $X,Y$ 轴投影长度和的 $2$ 倍平均值。设夹角为 $\theta$，则答案为：

$$$
E=\frac{2L}{2\pi}\int_0^{2\pi}(|\cos\theta|+|\sin\theta|)d\theta
$$$

考虑四个象限对称性去绝对值易得： 

$$$
E=\frac{8L}{2\pi}\int_0^{\frac{\pi}{2}}(\cos\theta+\sin\theta)d\theta=\frac{8L}{\pi}
$$$

考虑推广到一般情况。显然任意时刻所求矩形的周长都等于凸包在坐标轴上的投影和。设凸包为 $C$，其周长为 $L$，当点集旋转 $\theta$ 时，令 $W(\theta)$ 表示点集在 $X$ 轴上的投影长度，$H(\theta)$ 为 $Y$ 轴上的投影长度。则在任意时刻，易有：$H(\theta)=W(\theta-\frac{\pi}{2})$。

故此时所求周长为 $P(\theta)=2(W(\theta)+W(\theta-\frac{\pi}{2}))$。对 $\theta$ 积分，得到：

$$$
E_P=\frac{1}{2\pi}\int_0^{2\pi}2(W(\theta)+W(\theta-\frac{\pi}{2}))d\theta
$$$

由于 $W(\theta)$ 是周期函数，易有：

$$$
\int_0^{2\pi}W(\theta)d\theta=\int_0^{2\pi}W(\theta-\frac{\pi}{2})d\theta$$$

故可推得：

$$$
E_P=\frac{2}{\pi}\int_0^{2\pi}W(\theta)d\theta
$$$

而根据柯西平均投影公式（感性理解就是上面线段的结论推广到任意凸图形），任意凸闭曲线在所有方向上的投影长度平均值，等于该闭曲线周长除以 $\pi$，即：

$$$
\frac{1}{2\pi}\int_0^{2\pi}W(\theta)d\theta=\frac{L}{\pi}
$$$

故所求答案为 $E_p=\frac{4L}{\pi}$，与猜测结论一致。求凸包的时间复杂度为 $O(n\log n)$，可轻松通过本题。
