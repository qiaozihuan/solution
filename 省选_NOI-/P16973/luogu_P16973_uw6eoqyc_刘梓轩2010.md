首先，草率的对下标 dp 是错误的。

考虑离散化，并把相邻的合并。

再考虑正难则反，将问题转化为找到最多的可保留的相邻位置。

发现只有相邻的且满足 $a_{i+1}=a_i+1$ 的可以保留，考虑 dp，扫值域。

考虑如何设计状态。

你发现，如果单纯地考虑在状态中记录小于等于 $a_i$ 的相关的信息是不可行的，这样在转移到 $a_i+1$ 时会出现问题。

考虑设 $f_i$ 表示现在已经考虑小于等于 $a_i$ 的数，且钦定 $a_i$ 在已排序的序列的最后一个，且强制保证 $a_{i+1}=a_i+1$，并强制保留这一对，最多能保留多少。

这样可以把跟保留相关的信息记录到状态中。

考虑从 $a_i$ 转移到 $a_{i+1}$。

发现，肯定是从所有 $a_i$ 中最大的 $f_i$ 转移过来。

但是要考虑限制，注意我们所设的状态，当拥有最大 $f_i$ 的 $a_i$ 恰好在要转移的 $a_{i+1}$ 前面一个时，且有不止一个 $a_{i+1}$，那么我们不能转移。

因此还要记一下次大值。

:::info[Code]
```c++
#include <bits/stdc++.h>
#define endl '\n'
#define int long long
#define fi first
#define se second
using namespace std;
const int N=1e6+10;
const int inf=0x3f3f3f3f3f3f3f3f;
int a[N],b[N],c[N],cnt,num;
int f[N];
vector<int> G[N];
signed main()
{
//	freopen(".in","r",stdin);
//    freopen(".out","w",stdout);
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],b[i]=a[i];
	sort(b+1,b+n+1);
	cnt=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+cnt+1,a[i])-b;
	for(int i=1;i<=n;i++) if(a[i]!=a[i-1]) c[++num]=a[i],G[a[i]].push_back(num);
	int maxn1=-inf,maxn2=-inf,p1=-1,maxn=0;
	for(int i=1;i<=n;i++) f[i]=-inf; 
	for(int i=1;i<cnt;i++)
	{
	    for(auto p:G[i])
	    {
	        if(c[p+1]!=c[p]+1) continue;
	        if(p1!=-1)
	        {
	            if(p1==p-1&&G[i].size()>1) f[p]=maxn2+1;
    	        else f[p]=maxn1+1;
            }
	        f[p]=max(f[p],maxn+1);
        }
        maxn=max(maxn,maxn1);
        maxn1=maxn2=-inf,p1=-1;
        for(auto p:G[i])
        {
            if(c[p+1]!=c[p]+1) continue;
            if(maxn1<=f[p]) maxn2=maxn1,maxn1=f[p],p1=p;
        }
    }
    for(auto p:G[cnt-1]) maxn=max(maxn,f[p]);
    cout<<num-maxn-1;
    return 0;
}
```
:::
