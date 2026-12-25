我了个奶龙题想一个礼拜这一块。我是不是可以退役了。破防了。

我们考虑这个题，第一反应是失配树。不会的可以自己搜板子学一下，就是一个以 kmp 的 border 所建的树。

然后我们发现一个问题，再建完失配树之后，你询问的某个前缀的答案一定是其到根上路径的一点的深度减去 $1$。这个点是我们要求的最上不符合要求点。

我们发现一个串的配源自于其子树的点，这个可以用 dsu on tree 去做。

然后我们发现这个串总数是 $n \log n$ 的，证明显然。

这样我们可以直接使用 set 非常低常数的启发式合并，时间复杂度 $O(n \log^2 n+ q \log n)$。瓶颈在于 set。

```cpp
#include <bits/stdc++.h>
using namespace std;

set<int>st;
int n,q;
char s[300005];
int kmp[300005];
vector<int>a[300005],len[300005];
int siz[300005],dep[300005],mxson[300005];
int fa[300005],lca[300005][20];
void build(){
	for(int i=1;i<=n;i++) if (kmp[i]) a[kmp[i]].push_back(i),fa[i]=kmp[i];
}
void dfs1(int w){
	lca[w][0]=fa[w];
	siz[w]=1;
	dep[w]=dep[fa[w]]+1;
	for(int i=1;(1<<i)<=dep[w];i++) lca[w][i]=lca[lca[w][i-1]][i-1];
	for(int i=0;i<a[w].size();i++){
		dfs1(a[w][i]);
		siz[w]+=siz[a[w][i]];
		if (siz[a[w][i]]>siz[mxson[w]]) mxson[w]=a[w][i];
	}
}
bool vis[300005];
set<int>::iterator it;
void queryans(int w){
	it=st.begin();
	for(;it!=st.end();){
		int rp=*it;
		len[w].push_back(rp);
		int x=rp+w;
		it=st.lower_bound(x);
	}
}
void calc(int w,int p){
	if (p>0) st.insert(w);
	else st.erase(w); 
	for(int i=0;i<a[w].size();i++){
		if (vis[a[w][i]]) continue;
		calc(a[w][i],p);
	}
}
void dfs2(int w,int p){
	for(int i=0;i<a[w].size();i++){
		if (a[w][i]==mxson[w]) continue; 
		dfs2(a[w][i],0);
	}
	if (mxson[w]) dfs2(mxson[w],1),vis[mxson[w]]=1;
	calc(w,1);vis[mxson[w]]=0;
	queryans(w);
	if (!p) calc(w,-1); 
}
void init(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;
	cin>>(s+1);
	int j=0;
	for(int i=2;i<=n;i++){
		while(j&&s[i]!=s[j+1]) j=kmp[j];
		if (s[i]==s[j+1]) j++;
		kmp[i]=j;
	//	cout<<kmp[i]<<endl; 
	}
	build();
	for(int i=1;i<=n;i++) if (kmp[i]==0) dfs1(i);
	for(int i=1;i<=n;i++) if (kmp[i]==0) st.clear(),dfs2(i,0);
}
void getans(int p,int k){
	if (k==1){
		cout<<1<<endl;
		return;
	}
	int u=p;
	for(int i=19;i>=0;i--){
		int v=lca[p][i];
		if (v==0) continue;
		if (len[v].size()<k||len[v][k-1]>u) p=v;
	}
	cout<<dep[p]-1<<endl;
}
void work(){
	cin>>q; 
	while(q--){
		int p,k;
		cin>>p>>k;
		getans(p,k);
	}
}
int main(){
//	freopen(".in","r",stdin);
//	freopen("pp.out","w",stdout);
	init();
	work();
	return 0;
}

```
