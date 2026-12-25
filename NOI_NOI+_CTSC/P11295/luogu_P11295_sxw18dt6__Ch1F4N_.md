来个简单点的做法。

不难发现一个池塘存在（也就是其中有至少一个昆虫）的时间是一个前缀。

考虑怎么把这个前缀求出来，你发现对于一个点可以二分答案，check 形如一个点加子树查，用 dfn 序转化后是点加区间查，对于所有点处理前缀考虑整体二分，每次处理时只传入有用的点（所有操作与查询的端点），区间加差分之后再暴力滚前缀和，由于只传入了有用的点，一层的复杂度是 $O(r-l+R-L)$，所以总的复杂度就是 $O((n+d) \log n)$。

求出这个前缀之后考虑怎么求解静态的答案，你发现是对于一个点 $u$ 而言，如果 $u$ 的祖先中没有与其同色的点，$u$ 就会对子树内所有查询产生贡献，考虑怎么维护出所有产生贡献的 $u$。

直接正着做不好做，考虑倒过来做，现在需要支持加点与维护每一种颜色的极低点（祖先中没有同色的点）。

考虑将一种颜色的所有点的 dfn 序插入一个数据结构里面，加入一个点时先判断这个点有没有被删除，没被删除就算入贡献，并把其子树内所有点用在数据结构中找后继的方式全部找出来删掉，注意如果删掉了算入贡献的点需要把其的贡献也一并删掉，维护对于子树的贡献可以用 dfn 序与树状数组简单维护，而这个数据结构可以手写链表简单实现，于是做到了 $O((n+d) \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf = 1e9;
const int maxn = 2e5+114;
const int maxd = 2e6+114;
int L[maxn],R[maxn],dfncnt,node[maxn];
vector<int> E[maxn];
int tr[maxn];//点加祖先链和 -> 子树加点和
int b[maxn],s[maxn],h[maxd];
int tim[maxn];//每个点被删除的时间（在第 tim[i] 次操作后被删除）
int lst[maxn],nxt[maxn];
int head[maxn],cov[maxn];
int vis[maxn];//一个点是否在产生贡献
int answer[maxd];//倒着做 
int n,d;
void dfs(int u,int fa){
	L[u]=++dfncnt;
	node[dfncnt]=u;
	for(int v:E[u]){
		if(v!=fa) dfs(v,u);
	}
	R[u]=dfncnt;
}
int pre[maxn];
int use[maxn];
void solve(int l,int r,vector<int> P,vector<int> Q){
	//P 点集合 Q 询问点集合
	int mid=(l+r)>>1;
	for(int i=l;i<=mid;i++) pre[L[h[i]]]++;
	for(int i=1;i<(int)P.size();i++) pre[P[i]]+=pre[P[i-1]];
	vector<int> Pl,Pr,Ql,Qr;
	for(int x:Q){
		int res=pre[R[x]]-pre[L[x]-1];
		if(b[x]<res) Ql.push_back(x);
		else b[x]-=res,Qr.push_back(x),tim[x]=max(tim[x],mid);
	}
	for(int i=l;i<=mid;i++) use[L[h[i]]]=1;
	for(int x:Ql) use[R[x]]=use[L[x]-1]=1;
	for(int x:P){
		if(use[x]==1){
			Pl.push_back(x);
			use[x]=0;
		}
	}
	for(int i=mid+1;i<=r;i++) use[L[h[i]]]=1;
	for(int x:Qr) use[R[x]]=use[L[x]-1]=1;
	for(int x:P){
		if(use[x]==1){
			Pr.push_back(x);
			use[x]=0;
		}
	}
	for(int x:P) pre[x]=0;
	if(l==r) return ;
	solve(l,mid,Pl,Ql);
	solve(mid+1,r,Pr,Qr);
}
void addseq(int l,int r,int c){
	int u=l;
	while(u<maxn) tr[u]+=c,u+=(u&(-u));
	u=r+1;
	while(u<maxn) tr[u]-=c,u+=(u&(-u));
}
int askseq(int u){
	int res=0;
	while(u>0) res+=tr[u],u-=(u&(-u));
	return res;
}
vector<int> Ins[maxd];
void delet(int u){
	int a=lst[u],b=nxt[u];
	if(a!=0) nxt[a]=b;
	if(b!=0) lst[b]=a;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>d;
	vector<int> P,Q;
	P.push_back(0);
	for(int i=1;i<=n;i++) cin>>b[i],Q.push_back(i),P.push_back(i);
	for(int i=1;i<=n;i++) cin>>s[i];
	for(int i=1;i<=d;i++) cin>>h[i];
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		E[u].push_back(v);
		E[v].push_back(u);
	}
	dfs(1,0);
	solve(1,d,P,Q);
	for(int i=1;i<=n;i++) Ins[tim[i]].push_back(i);
	for(int i=1;i<=n;i++){
		if(head[s[node[i]]]!=0){
			lst[i]=head[s[node[i]]];
			nxt[head[s[node[i]]]]=i;
		}
		head[s[node[i]]]=i;
	}
	for(int i=d;i>=1;i--){
		for(int x:Ins[i]){
			if(cov[L[x]]==0){
				//还没被覆盖
				while(nxt[L[x]]!=0&&nxt[L[x]]<=R[x]){
					int y=node[nxt[L[x]]];
					if(vis[y]==1){
						vis[y]=0;
						addseq(L[y],R[y],-1);
					}
					cov[L[y]]=1;
					delet(L[y]);
				}
				vis[x]=1;
				addseq(L[x],R[x],1);
			}
		}
		answer[i]=askseq(L[h[i]]);
	}
	for(int i=1;i<=d;i++) cout<<answer[i]<<' ';
	return 0;
}
```
