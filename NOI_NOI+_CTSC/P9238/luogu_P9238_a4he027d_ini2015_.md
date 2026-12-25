被 $O(n^{0.4})$ 吓哭了。

首先推一下式子，你发现一个位置 $i$ 被翻转当且仅当 $\mu(i)\not = 0$，因为 $\mu(i)\in\{-1,0,1\}$，我们要求的就是 $\sum_{i=1}^n\mu^2(i)$。

考虑对 $\mu^2(i)$ 进行处理，我们记 $i=\prod p_i^{\alpha_i},j=\prod p_i^{\lfloor \frac{\alpha_i}2 \rfloor}$，那么：
$$
\mu^2(i)=[m=1]=\sum_{d|m}\mu(d)=\sum_{d^2|n}\mu(d)
$$
于是有：
$$
\begin{aligned}
\sum_{i=1}^n\mu^2(i)&=\sum_{i=1}^n\sum_{d^2|n}\mu(d) \\
&=\sum_{d=1}^{\lfloor \sqrt n \rfloor}\mu(d)\lfloor \frac{n}{d^2}\rfloor
\end{aligned}
$$
然后就可以愉快的做到 $O(\sqrt n)$ 了。

你发现有 $\lfloor \frac{n}{d^2}\rfloor$ 的形式，这个东西和正常的整除分块不一样，这个时候介绍：
#### 任意指数整除分块
其实也是很简单的东西，在此我们只简单介绍结论。

我们要解决形如
$$
\sum_{i=1}^{\lfloor n^{\frac \alpha \beta} \rfloor}f(\lfloor \frac {n^{\alpha}}{i^{\beta}}\rfloor)g(i)
$$
的式子。

我们对 $i$ 与 $\frac {n^{\alpha}}{i^{\beta}}$ 的大小分类讨论，可以知道此时可以分成 $n^{\frac {\alpha}{1+\beta}}$ 段，假设 $g(i)$ 的前缀和是 $O(1)$ 求出来的，那么我们求整个式子的时间复杂度就是 $O(n^{\frac {\alpha}{1+\beta}})$。

对于一段，我们钦定左端点为 $l$，$d=\lfloor \frac {n^{\alpha}}{l^{\beta}}\rfloor$，那么右端点的位置为 $\lfloor \frac{n^{\frac{\alpha}{\beta}}}{d^{\frac 1 {\beta}}}\rfloor$。

数论分块之后，我们需要处理一个 $\mu(i)$ 前缀和的形式，使用杜教筛即可，时间复杂度是 $O(n^{0.4})$ 的，我不会证明。
```
#define int long long
const int N=1e7+5;
int n,m;
bool flag[N];
int mu[N],cnt;
int pri[N/10];
void build(){
	mu[1]=1;
	for(int i=2;i<N;i++){
		if(!flag[i]){
			pri[++cnt]=i;
			mu[i]=-1;
		}
		for(int j=1;j<=cnt&&i*pri[j]<N;j++){
			flag[i*pri[j]]=1;
			if(i%pri[j]==0){
				mu[i*pri[j]]=0;
				break;
			}
			else mu[i*pri[j]]=-mu[i];
		}
		mu[i]+=mu[i-1];
	}
}
map<int,int> mp;
int sum(int x){
	if(x<N)return mu[x];
	if(mp.find(x)!=mp.end())return mp[x];
	ll res=1;
	for(int l=2,r;l<=x;l=r+1){
		r=x/(x/l);
		res-=(r-l+1)*sum(x/l);
	}
	mp[x]=res;
	return res;
}
signed main(){
	n=read(),m=sqrtl(n);
	build();
	int ans=0;
	for(int l=1,r;l<=m;l=r+1){
		int d=n/l/l;
		r=sqrt(n/d);
		ans+=d*(sum(r)-sum(l-1));
	}
	printf("%lld\n",ans);
}
```
