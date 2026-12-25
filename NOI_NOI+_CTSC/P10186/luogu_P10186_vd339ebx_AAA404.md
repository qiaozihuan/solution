先考虑计算左上角的贡献，做过 [P1447](https://www.luogu.com.cn/problem/P1447) 的同学应该都看出来，贡献的计算显然是：

$$\sum_{i=1}^{n} \sum_{j=1}^{i-1} [\gcd(i,j)=1] \times \lfloor \frac{n}{i} \rfloor ^2$$

后面一坨可以数论分块，前面一坨可以瞪出其实就是 $\varphi(i)$。

右下角和左上角计算相同，加上对角线贡献为 $n^2$，答案就是：

$$n^2 + 2 \times \sum_{i=1}^{n} \varphi(i) \times \lfloor \frac{n}{i} \rfloor ^2$$

可以数论分块，欧拉函数区间和可以差分成前缀差，用杜教筛即可。

时间复杂度：$O(n^{\frac{2}{3}})$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e7+5,mod=1e9+7;
int n,phi[N],L,sum[N],pri[N],tot;
bool np[N];
void init(int L)
{
	np[1]=phi[1]=1;
	for(int i=2;i<=L;i++)
	{
		if(!np[i])
		pri[++tot]=i,phi[i]=i-1;
		for(int j=1;j<=tot&&i*pri[j]<=L;j++)
		{
			np[i*pri[j]]=1;
			if(i%pri[j]==0){phi[i*pri[j]]=phi[i]*pri[j];break;}
			phi[i*pri[j]]=phi[i]*phi[pri[j]];
		}
	}
	for(int i=1;i<=L;i++)sum[i]=sum[i-1]+phi[i];
	return;
}
map<long long,long long>sum_map;
int S(int x)
{
	if(x<=L)return sum[x];
	if(sum_map[x])return sum_map[x];
	long long ans=x*(x+1)/2ll;
	for(int i=2;i<=x;)
	{
		int nxt=x/(x/i);
		ans=(ans-(nxt-i+1)*S(x/i)%mod+mod)%mod;
		i=nxt+1;
	}
	return sum_map[x]=ans;
}
signed main()
{
	clock_t c1=clock();
#ifdef LOCAL
 	freopen("1.in","r",stdin);
 	freopen("1.out","w",stdout);
#endif
    ios::sync_with_stdio(0);
 	cin.tie(0);cout.tie(0);
	cin>>n;
	L=(long long)pow(n,0.66666666666);
	init(L);
	int pre=1,ans=0;
	for(int i=1;i<=n;)
	{
		int nxt=n/(n/i);
		int cur=S(nxt);
		(ans+=(n/i)*(n/i)%mod*(cur-pre)%mod)%=mod;
		pre=cur,i=nxt+1;
	}
	cout<<(ans*2+n*n)%mod;
#ifdef LOCAL
	cerr<<"Time used:"<<clock()-c1<<"ms";
#endif
 	return 0;
}
```
