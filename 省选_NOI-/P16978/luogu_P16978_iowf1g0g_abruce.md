和其它题解一样，可以通过线性筛素数，然后把素数 $p$ 放到所有出现过的 $a_i$ 且其为 $p$ 的倍数的桶里面。然后扫一遍得到这些质因子出现最晚位置，来得到每个数最大可管辖左端点 $l_i$，$r_i$ 同理。  
接下来考虑如何建树，我们发现这个树类似于笛卡尔树（上层相当于要覆盖更多的区间），因此与笛卡尔树 $O(n)$ 建树法类似，我们维护一个当前的右子树序列的栈，栈上满足每个节点都能当它上一个节点的右儿子。  
接下来我们插入一个新点 $i$。首先，如果某个祖先的 $r_u<i$，那么它一定不能当 $i$ 的祖先。因此我们维护到栈的 $r$ 最小值 $mnr$，如果 $mnr<i$ 就一直弹栈。  
对于这些弹栈的点，它们的归宿是只能作为 $i$ 的左儿子，因此如果 $l_i$ 不能管辖到它们的管辖区间，就直接非法。  
接下来如果合法，我们可以继续弹栈，如果我们现在的 $r_i>mnr$，并且左子树还能被 $l_i$ 管辖到。显然通过这样的贪心，每一步得到的 $mnr$ 不可能更大了，因此不会漏过合法的解。  
最后将右子树连起来即可。除去得到 $l_i,r_i$ 部分复杂度为 $O(n)$，比其它题解 $O(n\log n)$ 更优。  

::::success[AC代码]
```cpp
#include<bits/stdc++.h>
#include<filesystem>
using namespace std;
typedef long long ll;
int read() {
	int x=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9') {
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9')x=x*10+c-'0',c=getchar();
	return x*f;
}
namespace tokido_saya {
	const int maxn=1e6+5,maxb=1e7+5;
	int n,a[maxn],l[maxn],r[maxn],lst[maxb],fac[maxb],p[maxn],pc,st[maxn],top,f[maxn],mnr[maxn];
	bool pd[maxb];
	vector<int> v[maxb];
	int main(){
		n=read();
		for(int i=1;i<=n;i++)a[i]=read(),pd[a[i]]=1,l[i]=1,r[i]=n;
		for(int i=2;i<maxb;i++)
		{
			if(!fac[i])
			{
				p[++pc]=fac[i]=i;
				for(int j=i;j<maxb;j+=i)if(pd[j])v[j].push_back(i);
			}
			for(int j=1;j<=pc&&p[j]<=fac[i]&&i*p[j]<maxb;j++)fac[i*p[j]]=p[j];
		}
		for(int i=1;i<=n;i++)
			for(auto p:v[a[i]])l[i]=max(l[i],lst[p]+1),lst[p]=i;
		for(int i=1;i<maxb;i++)lst[i]=n+1;
		for(int i=n;i;i--)
			for(auto p:v[a[i]])r[i]=min(r[i],lst[p]-1),lst[p]=i;
		mnr[0]=1e9;
		for(int i=1;i<=n;i++)
		{
			int pd=0;
			while(top&&mnr[top]<i)
			{
				if(l[i]>st[top-1]+1)return puts("impossible"),0;
				f[st[top]]=st[top-1],top--,pd=1;
			}
			while(top&&mnr[top]<=r[i]&&l[i]<=st[top-1]+1)f[st[top]]=st[top-1],top--,pd=1;
			if(pd)f[st[top+1]]=i;
			st[++top]=i,mnr[top]=min(r[i],mnr[top-1]);
		}
		while(top>1)f[st[top]]=st[top-1],top--;
		for(int i=1;i<=n;i++)cout<<f[i]<<" \n"[i==n];
		return 0;
	}
}
int main() {
	return tokido_saya::main();
}
```
::::
