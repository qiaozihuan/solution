赛时想出来了，但是来不及了。

先考虑并不完全朴素的暴力，记 $p_x$ 表示 $x$ 的父亲。将 $s_x$ 的计算拆开，分为以下三种（建议画图理解）：
- $\operatorname{LCA*}(x,i_1)$ 为 $p_x$ 的祖先：此时每个 $i_1$ 都满足 $\operatorname{LCA*}(p_x,i_1)=\operatorname{LCA*}(x,i_1)$。因此为 $\sum f(i_1+d_{\operatorname{LCA*}(p_x,i_1)})$。
- $\operatorname{LCA*}(x,i_2)$ 为 $p_x$：此时每个 $i_2$ 都满足在 $p_x$ 的子树内且不在 $x$ 的子树内，不妨容斥一下，**记 $u$ 表示在 $p_x$ 的子树内的点，记 $v$ 表示在 $x$ 的子树内的点**。因此为 $\sum f(u+d_{p_x})-\sum f(v+d_{p_x})$。
- $\operatorname{LCA*}(x,i_3)$ 为 $x$：此时每个 $i_3$ 都满足在 $x$ 的子树内。因此为 $\sum f(v+d_x)$。

$s_x$ 为三个相加，不难发现 $\sum f(i_1+d_{\operatorname{LCA*}(p_x,i_1)})+\sum f(u+d_{p_x})=s_{p_x}$。于是 $s_x=s_{p_x}+\sum f(v+d_x)-\sum f(v+d_x-1)$。

考虑怎么求出后面的两个东西。本质上，相当于我们每找到一个节点就将 $v+d_v$ 加入一个可重集，求出可重集内所有数经过 $f$ 映射后的和，求得即为前面的东西；然后将可重集内的所有数减去 $1$，求出可重集内所有数经过 $f$ 映射后的和，求得即为后面的东西。

发现这个 $f$ 映射和二进制密切相关，尝试使用 01-Trie 解决，首先因为是在树上，所以可以很方便的合并 01-Trie，并更新当前可重集中所有数经过 $f$ 映射后的和，同节点权值直接相加即可。

关键是如何处理所有数减去 $1$，联想小学时的减法，我们如果在末尾遇到连续的一串 $0$，那么需要把它们全部变成 $1$，直到出现第一个 $1$，将其变成 $0$。把这个过程放到 Trie 上，首先我们需要从低位到高位建 Trie，然后每次相当于交换左右儿子，并且递归进交换后的右儿子。

时间复杂度 $O(Tn\log n)$。

代码展示：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,m,x,y,a[21][2],d[200001],p,t[5000001][2],r[200001];
long long w[5000001],s[200001],c;
vector<int>g[200001];
inline long long insert(int i,int v,int h){
	long long k=a[h][v&1];
	if(h!=20){
		if(t[i][v&1]==0){
			p++;
			t[i][v&1]=p;
			t[p][0]=t[p][1]=w[p]=0;
		}
		k=k*insert(t[i][v&1],v>>1,h+1)%m;
	}
	w[i]=(w[i]+k)%m;
	return k;
}
inline int merge(int i,int j){
	if(i==0||j==0){
		return i+j;
	}
	w[i]=(w[i]+w[j])%m;
	t[i][0]=merge(t[i][0],t[j][0]);
	t[i][1]=merge(t[i][1],t[j][1]);
	return i;
}
inline void update(int i,int h){
	swap(t[i][0],t[i][1]);
	if(t[i][1]!=0){
		update(t[i][1],h+1);
	}
	w[i]=(w[t[i][0]]*a[h][0]+w[t[i][1]]*a[h][1])%m;
}
inline void dfs(int i,int j){
	d[i]=d[j]+1;
	p++;
	r[i]=p;
	t[p][0]=t[p][1]=w[p]=0;
	for(int k:g[i]){
		if(k!=j){
			dfs(k,i);
			r[i]=merge(r[i],r[k]);
		}
	}
	insert(r[i],i+d[i],0);
	s[i]=w[r[i]];
	if(i!=x){
		update(r[i],0);
		s[i]=(s[i]-w[r[i]]+m)%m;
	}
}
inline void calc(int i,int j){
	s[i]=(s[i]+s[j])%m;
	for(int k:g[i]){
		if(k!=j){
			calc(k,i);
		}
	}
}
signed main(){
	cin.tie(nullptr)->sync_with_stdio(0);
	cin>>n;
	for(int i=1;i<=n-1;i++){
		cin>>x>>y;
		g[x].push_back(y);
		g[y].push_back(x);
	}
	cin>>q;
	while(q--){
		p=c=0;
		cin>>x>>m;
		for(int i=0;i<=20;i++){
			cin>>a[i][0];
		}
		for(int i=0;i<=20;i++){
			cin>>a[i][1];
		}
		dfs(x,0);
		calc(x,0);
		for(int i=1;i<=n;i++){
			c^=s[i]*i;
		}
		cout<<c<<'\n';
	}
	return 0;
}
```
