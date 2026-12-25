这题和 binary 比较像吧。

#### 思路分析

二进制题考虑从大往小了贪心，我们设现在贪到了第 $i$ 位，那么显然有第 $i+1\sim 60$ 位和查询的数 $q$ 相同，设现在的操作次数为 $now$。

那么看这一位，如果前面的 $now$ 已经使第 $i$ 位有值了，那么我们看 $q$ 要不要求这一位有值，如果不要求说明超额完成，直接退出循环即可，否则往后去判下一位即可。

如果不要求这一位为 $1$ 且也达不到目标，那正好，往后判断即可。

否则说明这一位必须为 $1$，这一段的最小增量 $\Delta=\min(2^i-(now+a_j)\bmod2^i)$，这是因为这样可以刚好存在 $now+a_j$ 在第 $i$ 位有值，然后 $now\leftarrow now+\Delta$ 即可。

直接做复杂度是 $\mathcal{O}(nq\log V)$ 的，容易用二分做到 $\mathcal{O}(n \log V \log n)$，依实现获得 $60\sim 100$ 不等。

考虑做到单 $\log $，直接优化查找过程是不现实的，这无法 $\mathcal{O}(1)$ 完成，考虑在模 $2^{i+1}$ 意义上做，然后将上面的第 $i$ 位有值的情况加上来，那么 $\Delta$ 如图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/fhi2wmey.webp)

我们设 $now$ 的第 $i$ 位为 $x$，那么我们要找的其实就是一个 $\Delta$ 使得有 $a_j+now+\Delta$ 的第 $i$ 位为 $1$，分类讨论。

- 若 $x=1$，那么如果有一个最小的 $a_j\bmod2^{i+1}<2^i$ 加上 $now$ 还是没有进位，$\Delta$ 显然为 $0$，否则我们可以找到最大的 $a_j\bmod2^{i+1}$，然后让它进一位，$\Delta$ 就为 $2^{i+1}+2^{i}-now-(a_j\bmod 2^{i+1})$。
- 否则我们找到最大的 $a_j\bmod 2^{i+1}<2^i$，这样一定是没有进位且最接近 $2^{i+1}-1$ 的，还有一种情况是找到最小的 $a_j\bmod2^{i+1}>2^i$，然后如果它加上 $now$ 是 $\le 2^{i+1}-1$ 那么也算上去，最后就是和上面一样的找到最大的 $a_j\bmod 2^{i+1}$ 去算贡献。


预处理 $mn_{i,0}$ 表示最大的 $a_j\bmod 2^{i+1}$ 且 $<2_i$，同理 $mn_{i,1}$ 为 $\le 2^i$ 的，然后 $mx$ 同理，这样我们就做到 $\mathcal{O}(n \log V)$ 了，可以通过。


#### 完整代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define lli long long
#define db long double
#define ull unsigned long long
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define pu push_back
#define mpr make_pair
#define lowb(x) (x&(-x))
#define ls(p) (p<<1)
#define rs(p) (p<<1|1)
#define G(x,k,b) (x*k+b)
#define mes(a,b) memset(a,b,sizeof a)
#define ui unsigned int
const int N=3e5+10;
const int inf=4e18;
const int mod=1000003;
int T,o;
int n,q,x;
int a[N];
int ph[N];
vector<int>vec[70];
int mx[70][2];
int mn[70][2]; 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>T>>o;
	F(i,0,61) ph[i]=(1ll<<i)-1;
	while (T--){
		cin>>n>>q;
		int mxz=0;
		F(i,1,n) cin>>a[i],mxz=max(mxz,a[i]);
		F(i,0,60){
			F(j,0,1) mx[i][j]=-inf,mn[i][j]=inf;
			F(j,1,n){
				if ((a[j]&ph[i+1])>=(1ll<<i)){
					mx[i][1]=max(mx[i][1],(a[j]&ph[i+1]));
					mn[i][1]=min(mn[i][1],(a[j]&ph[i+1]));
				}
				else{
					mx[i][0]=max(mx[i][0],(a[j]&ph[i+1]));
					mn[i][0]=min(mn[i][0],(a[j]&ph[i+1]));
				}
			}
		}
		int now=0;
		F(r,1,q){
			cin>>x;
			x^=(now*o);
			if (x<=mxz){
				now=0;
				cout<<0<<' ';
				continue;
			}
			now=0;
			R(i,60,0){
//				cout<<i<<' '<<now<<'\n';
				if ((x>>i)&1){
					int q=now&ph[i+1];
					int delta=inf;
					if (q>>i&1){
						if (mx[i][1]!=-inf){
							delta=min(delta,(1ll<<i+1)+(1ll<<i)-mx[i][1]-q);
						}
						if (mx[i][0]!=-inf){
							delta=min(delta,(1ll<<i+1)+(1ll<<i)-mx[i][0]-q);
						}
						if (mn[i][0]!=inf){
							if ((mn[i][0]+q)>>i&1) delta=0;
						}
					}
					else{
						if (mx[i][0]!=-inf){
							delta=min(delta,(1ll<<i)-mx[i][0]-q);
						}
						if (mn[i][1]!=inf && mn[i][1]+q<(1ll<<i+1)){
							delta=min(delta,(1ll<<i)-mn[i][1]-q);
						}
						if (mx[i][1]!=-inf){
							delta=min(delta,(1ll<<i+1)+(1ll<<i)-mx[i][1]-q);
						}
					}
//					cout<<i<<' '<<delta<<"AA"<<'\n';
					delta=max(delta,0ll);
					now+=delta;
				}
				else{
					bool p=0;
					int q=now&ph[i+1];
					if (q>=(1ll<<i)){
						if (mn[i][0]!=inf && q+mn[i][0]<=(1ll<<i+1)-1) p=1;
						if (mx[i][1]!=-inf && q+mx[i][1]>=(1ll<<i+1)+(1ll<<i)) p=1;
					}
					else{
						if (mx[i][0]!=-inf && q+mx[i][0]>=(1ll<<i)) p=1;
						if (mn[i][1]!=inf && q+mn[i][1]<=(1ll<<i+1)-1) p=1;
					}
					if (p) break;
				}
			}
			cout<<now<<' ';
		}
		cout<<'\n';
	}
	return 0;
}
```
