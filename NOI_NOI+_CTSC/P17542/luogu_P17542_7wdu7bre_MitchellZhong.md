# Solution

推式子题， 看到 @chen_zhe 的题解就绷不住了。

$g(\theta)$ 是突多边形 $C$ 在法向量 $u_\theta=(\cos(\theta),\sin(\theta))$，方向上的最大投影与避难所 $(a,b)$ 在该方向上投影的差值：

$$g(\theta)=\max_{P\in C} (P\cdot u_\theta)-(a\cos \theta+b \sin \theta)$$
安全水平 $f(a,b)$ 为 $\theta$ 在 $[0,2\pi)$ 中均匀随机时 $g_\theta$ 的期望。

$$f(a,b)=\frac{1}{2\pi}\int_0^{2\pi} g_\theta d \theta=\frac{1}{2\pi}\int_{0}^{2\pi}\max_{P\in C} (P\cdot u_\theta)d\theta-\frac{1}{2\pi}\int_{0}^{2\pi}(a\cos \theta+b \sin \theta)d\theta$$

注意到减数项：

$$\int_{0}^{2\pi}\cos\theta\  \mathrm{d} \theta=0,\int_{0}^{2\pi}\sin\theta\  \mathrm{d} \theta=0$$

所以减数项是滚木。

所以安全水平是常数

$$f(a,b)=\frac{1}{2\pi}\int_{0}^{2\pi}h(\theta)\mathrm{d}\theta$$

其中

$$h(\theta)=\max_{P\in C} (P\cdot u_\theta)$$

是该凸集的支撑函数。

根据柯西周长公式，二维凸多边形支撑函数在整个圆周上的积分恰好等于该凸多边形的周长。

$$\int_{0}^{2\pi}h(\theta)\mathrm{d}\theta=C$$

$$ans=\frac{C}{2\pi}=\frac{\sum_{i=1}^{n}\sqrt{(x_{i+1}-x_i)^2+(y_{i+1}-y_i)^2}}{2\pi}$$

做完了。

## Code

我去这还要看吗？

```cpp
const double pi=acos(-1.0);
int n;
int x[100005],y[100005];
signed main(){
    int t;
    cin>>t;
    while(t--){
        cin>>n;
        for(int i=1;i<=n;i++){
            cin>>x[i]>>y[i];
        }
        x[n+1]=x[1];
        y[n+1]=y[1];
        double ans=0;
        for(int i=1;i<=n;i++){
            ans+=sqrt(1.0*(x[i+1]-x[i])*(x[i+1]-x[i])+(y[i+1]-y[i])*(y[i+1]-y[i]));
            // printf("%.15lf,%.15lf\n",sqrt(1.0*(x[i+1]-x[i])*(x[i+1]-x[i])+(y[i+1]-y[i])*(y[i+1]-y[i])),ans);
        }
        // printf("%.15lf\n",ans);
        ans/=2.0*pi;
        printf("%.15lf\n",ans);
    }
    return 0;
}
```
