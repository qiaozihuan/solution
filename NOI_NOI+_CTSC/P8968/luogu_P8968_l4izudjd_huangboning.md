好题。

首先要会[弱化版](https://www.luogu.com.cn/problem/P8966)。弱化版的结论是这样的：$ans=\min(ans\cdot 2,ans+s_w)$。发现对于第一种情况，$ans$ 每次都会乘二，所以最多执行 $\log V$ 次。所以考虑第二种情况如何优化。发现祖先中下一个满足 $ans$ 能乘二的点，它的兄弟一定满足 $s_x\geq ans$。这个点到下一个点的总贡献可以树上前缀和处理，问题是如何找到这个点。

发现直接预处理是 $O(nV)$ 的显然炸，因此考虑一个折中的方案。对每个点用数组 $f_{i,j}$ 表示向上第一个兄弟子树大小大于 $2^j$ 的点。这样，如果在 $x$ 处 $ans$ 不能乘二，那下一个能乘二的至少是 $y=f_{i,\left\lfloor{\log ans}\right\rfloor}$。注意，$y$ 不一定能使 $ans$ 乘二，但因为 $2^{\left\lfloor{\log ans}\right\rfloor}\ge\frac{ans}{2}$，所以 $ans$ 至少乘了 $\frac{3}{2}$，整体还是 $O(n\log V)$。

时间空间都很死，喜提最劣解。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,s[1000010],l[1000010],r[1000010],fa[1000010],w[1000010],f[1000010][60],ans,x;
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=2;i<=n;i++){
		cin>>fa[i];
		if(!l[fa[i]])l[fa[i]]=i;
		else r[fa[i]]=i;
	}
	for(int i=1;i<=n;i++)cin>>s[i];
	for(int i=n;i>=1;i--)s[fa[i]]+=s[i];
	s[0]=0;
	for(int i=0;i<60;i++)f[1][i]=1;
	for(int i=1;i<=n;i++){
		w[l[i]]=w[i]+s[r[i]];
		w[r[i]]=w[i]+s[l[i]];
		for(int j=0;j<60;j++){
			if(s[r[i]]>(1ll<<j))f[l[i]][j]=l[i];
			else f[l[i]][j]=f[i][j];
			if(s[l[i]]>(1ll<<j))f[r[i]][j]=r[i];
			else f[r[i]][j]=f[i][j];
		}
	}
	for(int i=1;i<=n;i++){
		ans=s[i],x=i;
		while(x>1){
			if((x==l[fa[x]]&&s[r[fa[x]]]>=ans)||(x==r[fa[x]]&&s[l[fa[x]]]>=ans))ans*=2,x=fa[x];
			else{
				int y=f[x][__lg(ans)];
				ans+=w[x]-w[y];x=y;
				if(x==1)break;
				if(x==l[fa[x]])ans+=min(ans,s[r[fa[x]]]);
				else ans+=min(ans,s[l[fa[x]]]);
				x=fa[x];
			}
		}
		cout<<ans<<" ";
	}
}
```
