调了一整天……

题意很清楚，我们首先发现 $A$ 是 $S[1:i]$ 的 border，然后发现若 $A=S[1:j]$ 是答案，那么 $A$ 的 border 一定是答案，这启发我们在失配树上二分。

考虑条件抽象化，记 $suf_{x,i}$ 表示 $S[1:x]$ **不重叠** 出现 $i$ 次的最后一次端点，那么判断一个前缀 $S[1:p]$ 是否合法只需判断：

- $p$ 在失配树上是 $i$ 的祖先。
- $suf_{p,k}\le i$。

考虑怎么求 $suf$，我们对每个 $x$，在后面暴力查找第一个同样的字符，这样复杂度是 $O(n^2\ln n)$，考虑优化查找的过程。我们发现每次判断可以等价于 $z_y\ge x$，我们求出来 $z$ 之后用 ST 表维护即可，这样求 $suf$ 的复杂度是 $O(n\ln n\log n)$。

接下来在失配树上二分即可，我写丑了，这里也是 $O(n\log ^2 n)$ 的。返回最下面节点的深度即可，总复杂度 $O(n\log ^2 n)$。

```
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
string s;
int n,q,z[N],nxt[N],st[N][20],K,fa[N][20],dep[N];
int ask(int l,int r){int o=__lg(r-l+1);return max(st[l][o],st[r-(1<<o)+1][o]);}
int F(int x,int k){for(int i=K;~i;i--)if(1<<i&k) x=fa[x][i];return x;}
vector<int> suf[N];
int find(int l,int r,int v){if(l>r) return -1;if(l==r) return z[l]>=v?l:-1;int mid=(l+r)>>1;return ask(l,mid)>=v?find(l,mid,v):find(mid+1,r,v);}
void init(){
	cin>>n>>s>>q,s='|'+s,z[1]=n,K=__lg(n);
	for(int i=2;i<=n;i++){int j=nxt[i-1];while(j&&s[j+1]!=s[i]) j=nxt[j];nxt[i]=s[j+1]==s[i]?j+1:0;}
	for(int i=2,l=1,r=1;i<=n;i++){
		if(i<=r) z[i]=min(z[i-l+1],r-i+1);
		while(i+z[i]<=n&&s[i+z[i]]==s[z[i]+1]) z[i]++;
		if(i+z[i]-1>r) l=i,r=i+z[i]-1;
	}for(int k=0;k<=K;k++)for(int i=1;i<=n;i++) st[i][k]=!k?z[i]:max(st[i][k-1],st[i+(1<<k-1)][k-1]);
	for(int i=1;i<=n;i++) suf[i].resize(n/i+5),dep[i]=dep[nxt[i]]+1;
	for(int i=1;i<=n;i++){
		int cnt=1,r=i+1,p=find(r,n,i);suf[i][1]=1;
		while(~p) suf[i][++cnt]=p,r=p+i,p=find(r,n,i);
		//for(int j=1;j<=cnt;j++) cout<<suf[i][j]<<' ';cout<<'\n';
	}for(int k=0;k<=K;k++)for(int i=1;i<=n;i++) fa[i][k]=!k?nxt[i]:fa[fa[i][k-1]][k-1];
}int check(int x,int i,int v){if(n/x<i) return 0;return suf[x][i]&&suf[x][i]+x-1<=v;}
int search(int l,int r,int i,int p){
	if(l==r) return check(F(p,dep[p]-l),i,p)?l:0;
	int mid=(l+r+1)>>1;
	return !check(F(p,dep[p]-mid),i,p)?search(l,mid-1,i,p):search(mid,r,i,p);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	init();
	for(int i=1,x,y;i<=q;i++){
		cin>>x>>y;
		if(y==1) cout<<"1\n";
		else cout<<search(1,dep[x],y,x)<<'\n';
	}
	return 0;
}
```
