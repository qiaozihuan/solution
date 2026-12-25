## [P5242 [USACO19FEB] Cow Dating P](https://www.luogu.com.cn/problem/P5242)

> 给定 $n$ 个物品和每一个被选中的概率 $p_i$，选一个区间使得区间内选且仅选一个物品的概率最大，求这个最大值。
>
> $n\le 10^6$。

容易得到一个区间 $[l,r]$ 的答案
$$
\large h(l,r)=\sum_{i=l}^{r} \frac{\displaystyle \prod_{j=l}^{r}(1-p_j)}{1-p_i}p_i=\left(\prod_{i=l}^{r}(1-p_i)\right)\left(\sum_{i=l}^{r}\frac{p_i}{1-p_i}\right)
$$
考虑记录前缀积 $\displaystyle f_i=\prod_{j=1}^{i} (1-p_j)$，前缀和 $\displaystyle g_i=\sum_{j=1}^{r} \frac{p_j}{1-p_j}$，于是有
$$
\large h(l,r)=\frac{f_r}{f_{l-1}}(g_r-g_{l-1})
$$
观察函数，对于固定的 $l$，当 $r$ 向右移时，$f_r$ 变小，$g_r$ 变大，加上画图和手模，我们猜一个结论：$h$ 是单峰的（证明待补）。于是考虑枚举左端点，三分 $h$ 的顶点，最后取所有左端点的答案的最大值即可。实现上我采用了在导数上二分的写法，此外还有一些细节在代码中给出。

时间复杂度 $O(n\log n)$，常数较小，目前最优解第一页。

```cpp
#include<iostream>
#include<algorithm>
#ifdef ONLINE_JUDGE
#define getchar() (p_==q_&&(q_=(p_=b_)+fread(b_,1,s_,stdin),p_==q_)?-1:*p_++)
#define putchar(x_) ((r_-o_<s_)?(*r_++=x_):(flush(),r_=o_,*r_++=x_))
bool t_=(std::cin.tie(0),std::cout.tie(0),std::ios_base::sync_with_stdio(0));
#endif
#define flush() (fwrite(o_,r_-o_,1,stdout),fflush(stdout),0)
#define exit(_) exit(flush())
using namespace std;constexpr int s_=1<<20;char b_[s_],o_[s_],*p_=b_,*q_=b_,*r_=o_;template<class T_>bool fr(T_&x_){x_=0;char c_=0,f_=0;do{if(c_=='-')f_=1;if((c_=getchar())==-1)return 0;}while(c_<48||c_>57);do {x_=x_*10+c_-48;if((c_=getchar())==-1)break;}while(c_>47&&c_<58);if(f_)x_=-x_;return 1;}template<class T_>void fw(T_ x_){char d_[40],l_=-1;if(x_<0)x_=-x_,putchar('-');do d_[++l_]=x_%10+48;while(x_/=10);do putchar(d_[l_]);while(~--l_);}

#define db long double // 此处应用long double，否则会因精度造成除以0的问题
constexpr int maxn=1e6+10;

int n;
db p[maxn],ans;
db f[maxn],g[maxn];

signed main(){
    fr(n);
    for(int i=1;i<=n;i++){
        int x;fr(x); // 此处应用int读入，否则会很慢
        p[i]=x/1e6;
    }
    f[0]=1;g[0]=0;
    for(int i=1;i<=n;i++)f[i]=f[i-1]*(1-p[i]);
    for(int i=1;i<=n;i++)g[i]=g[i-1]+p[i]/(1-p[i]);
    for(int i=1;i<=n;i++){
        auto h=[&](int x){return f[x]/f[i-1]*(g[x]-g[i-1]);};
        int l=i,r=n,res=n; // 此处res的默认值应为n，因为h(n+1)未定义，二分到n时不一定能得到正确的答案
        while(l<=r){
            int mid=(l+r)>>1;
            if(h(mid)>h(mid+1))res=mid,r=mid-1;else l=mid+1;
        }
        ans=max(ans,h(res));
    }
    fw((int)(ans*1e6));
    exit(0);
}
```
