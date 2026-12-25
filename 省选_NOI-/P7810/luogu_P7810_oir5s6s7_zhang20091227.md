### 思路

我们设计 $dp_i$ 的定义为以第 $a_i$ 结尾的序列最多划分的子段长度，由此可以推得动态规划转移方程：
$$
dp_i=\max_{a_i>a_j,\gcd(a_i,a_j)>1,i>j}(dp_{j-1}+1,dp_i)
$$
特别的，当 $j>1,dp_{j-1}=0$ 时，状态不能进行转移，因为在序列 $\left[1,j-1\right]$ 中划分不出满足条件的子串，这种状态是不合理的（就是这里我卡了两个小时）。

现在我们对每一种限制条件进行处理：

1. $a_i>a_j$ 这是显然的权值线段树或是树状数组可以解决的。
2. $\gcd(a_i,a_j)>1$ 首先想到的是通过枚举 $j$ 来解决，但是这样时间复杂度会达到 $\mathcal{O}(n^2)$ 通过不了数据，那么我们换一个对象进行枚举是否会降低时间复杂度呢？是的，我们可以枚举 $a_i$ 与 $a_j$ 的公共质因数。

### 解法

我们先使用线性筛预处理出所有可能出现（数据范围以内）的质数，然后拆解每一个 $a_i$ 的质因数，记录下来进行离散化，然后对 $a_i$ 进行离散化，对每一个质因数建立一颗权值树状数组（权值树状数组里面下标为 $a_i$，对应的值为 $dp_{j-1}+1$，从而可以直接调用进行转移），进行动态规划的转移。

```cpp
#include <bits/stdc++.h>
// #define int long long
using namespace std;
int const N=2e5+5,mx=1e9;
int n,a[N],prim[N],cnt,dp[N],idx,c[N];
inline void read(int& a)
{
	int s = 0, w = 1;
	char ch = getchar();
	while (ch < '0' || ch>'9')
	{
		if (ch == '-')
			w = -1;
		ch = getchar();
	}
	while (ch >= '0' && ch <= '9')
	{
		s = s * 10 + ch - '0';
		ch = getchar();
	}
	a = s * w;
}
void write(int x)
{
    if(x<0)
        putchar('-'),x=-x;
    if(x>9)
        write(x/10);
    putchar(x%10+'0');
    return;
}
int b[N];
bool jd[N];
vector<int> vv[N];//每一个数的所有质因数
unordered_map<int,int> tr[4*N],mp;
int lowbit(int x){return x&(-x);}
void add(int k,int val,int tp){//tp 表示这棵树是属于哪一个质因数
	for(int i=k;i<=n;i+=lowbit(i)){
		if(tr[tp].find(i)!=tr[tp].end())
			tr[tp][i]=max(tr[tp][i],val);
		else tr[tp][i]=val;
	}
}
int query(int k,int tp){//tp 表示这棵树是属于哪一个质因数
	int res=-1;
	while(k){
		if(tr[tp].find(k)!=tr[tp].end())
			res=max(res,tr[tp][k]);
		k-=lowbit(k);
	}
	return res;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	for(int i=2;i<=33300;i++){
		if(!jd[i]){prim[++cnt]=i;}
		for(int j=1;j<=cnt&&i*prim[j]<=33300;j++){
			jd[i*prim[j]]=1;
			if(i%prim[j]==0)break;
		}
	}
	read(n);
	for(int i=1;i<=n;i++){
		read(a[i]);
		b[i]=a[i];
	}
	sort(b+1,b+1+n);
	for(int i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+1+n,a[i])-b;
	}
	for(int i=1;i<=n;i++){
		if(b[i]!=b[i-1]){
			int p=b[i];
			for(int j=1;j<=cnt&&prim[j]<=p;j++){
				if(p%prim[j]==0&&mp.find(prim[j])==mp.end())
				{
					mp[prim[j]]=++idx;
				}
                if(p%prim[j]==0)
                    vv[i].push_back(mp[prim[j]]);
				while(p%prim[j]==0)
					p=p/prim[j];
			}
			if((p>1)&&(mp.find(p)==mp.end()))
				mp[p]=++idx;
			if(p>1)
				vv[i].push_back(mp[p]);
		}
	}
	memset(dp,-1,sizeof(dp));
	dp[0]=0;
	for(int i=1;i<=n;i++){
		//直接调用vv[a[i]]
		for(auto v:vv[a[i]]){
			if(tr[v].size()){
				dp[i]=max(dp[i],query(a[i]-1,v));
			}
		}
		for(auto v:vv[a[i]]){
			if(dp[i-1]!=0||i==1)add(a[i],dp[i-1]+1,v);//就是这里，必须状态合法才能进行转移
		}
	}
	write(dp[n]==0?-1:dp[n]);
	return 0;
}
```
