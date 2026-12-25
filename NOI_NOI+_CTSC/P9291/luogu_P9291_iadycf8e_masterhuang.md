推销[博客](https://www.cnblogs.com/HaHeHyt/p/17773631.html)！第 $11$ 篇。

人类智慧题。需要一些矩阵乘法的知识辅助理解。

首先 $O(n\log n)$ 次操作时容易的，按顺序把 $n\to 1$ 依次归位即可。每个数归位由于每次距离减半于是是 $\log n$ 的。

这时候随机一下会不会很优秀？但是有佬证明了这个算法期望下依然是 $O(n\log n)$ 次的。不足以通过。

---

到了人类智慧部分了，看这个结构本来不是很好逆，但是依然要逆。

不妨设初始排列为 $p$，$1\sim n$ 的排列为 $I$。操作为 $f_1,f_2,\dots,f_k$，则 $p\circ f_1\circ f_2\circ\dots\circ f_k=I$。

考虑左右求逆。操作本质为矩阵乘法，于是类似的做。同时 $1\sim n$ 的排列可以看做单位矩阵。

于是 $f_k^{-1}\circ \dots \circ f_2^{-1}\circ f_1^{-1}\circ p^{-1}=I$。由于矩乘中 $AB=I\Leftrightarrow BA=I$，于是 $p^{-1}\circ f_k^{-1}\circ \dots \circ f_2^{-1}\circ f_1^{-1}=I$。

- 令逆操作 $f^{-1}=g$，相当于对**逆排列** $p'=p^{-1}$ 进行编号 $k\to 1$ 的**逆操作**，最终要变成 $1\sim n$ 的排列。

---

同样的，我们依然按顺序把 $n\to 1$ 依次归位。然后把操作逆序输出。

观察对 $[1,2i]$ **逆操作**，则位置 $i$ 上的数变到位置 $2i$ 了。同时 $\forall \frac{i}{2}<w<i$ 的位置 $w$，对 $[2w-i+1,i]$ **逆操作**即可把位置 $w$ 上的数移动到位置 $i$ 上。

设 $i$ 在位置 $w\le i$。如果 $w\neq i$，我们先把 $w$ 倍增到 $(\frac{i}{2},i]$ 范围，而后进行一次**逆操作**即可。次数为 $\log_2(i/w)\le \log_2 i-\log_2 w+1$。

看似没有优化？但是不妨先进行随机打乱，此时假设 $p$ 在 $[1,i]$ 中随机选取，则 $E(\log _2(w))=\dfrac{\log_2(i!)}{i}\sim \log_2\left(\sqrt[2i]{2\pi i}\times \dfrac{i}{e}\right)=\log_2i-\log_2(e)+C$。

其中 $C>0$ 是极小的余项，可以用函数图像感受一下。近似部分用了 **Stirling** 公式估计阶乘。

于是 $\log_2 i-\log_2 w+1\sim \log_2e+1$，于是总次数估计为 $2n\sim 3n$ 次。足以通过。事实上次数上界设为 $6000$ 也能飞快就出结果。

---

关于随机打乱：方法是随机选常数个区间进行**逆操作**。直接对 $p'$ 这样做即可，还原为 $1\sim n$ 后，最后逆序输出时这样显然不影响正确性。

注意最开始是对**逆排列**进行上述操作！具体细节看代码，代码很短。

代码：

```cpp
#include<bits/stdc++.h>
#define P pair<int,int>
#define fi first
#define se second
#define LL long long
#define fr(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
using namespace std;
mt19937 rnd(time(0));
const int N=3e3+5,M=1.5e4+5;
int n,a[N],b[N],c[N],tot;P ans[M];
inline void rep(int l,int r)
{
	ans[++tot]={l,r};int t=l;
	for(int i=l;i<=r;i++) c[i]=b[i];
	for(int i=l+1;i<=r;i+=2) b[i]=c[t++];
	for(int i=l;i<=r;i+=2) b[i]=c[t++];
}
int main()
{
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);cin>>n;
	for(int i=1,x;i<=n;i++) cin>>x,a[x]=i;
	do
	{
		memcpy(b,a,sizeof(b));tot=0;
		for(int i=1;i<=52;i++)
		{
			int l=rnd()%n+1,r=rnd()%n+1;
			if(l>r) swap(l,r);rep(l,r);
		}
		for(int i=n;i;i--) if(b[i]^i)
		{
			int w=i;while(b[w]^i) w--;
			while((w<<1)<=i) rep(1,w<<=1);
			if(w^i) rep(2*w-i+1,i);
		}
	}while(tot>7500);cout<<tot<<"\n";
	for(int i=tot;i;i--) cout<<ans[i].fi<<" "<<ans[i].se<<"\n";
	return 0;
}
```
