记 $dp_x$ 为 $x$ 节点的深度。

假如不用 cache，答案为 $\sum dp_x\times a\times c_x$。

假设我们将单词 $w_1,w_2,\dots,w_k$ 加入了cache，将 $w$ 按照字典序（也就是 dfs 序）排序，那么答案会**减少** $\sum ((dp_{w_i}-dp_{\operatorname{LCA}(w_{i-1},w_i)}-1)\times a-b)\times c_{w_i}$，因为 $dp_{\operatorname{LCA}(w_{i-1},w_i)}$ 就是 $w_i$ 和 $w_{i-1}$ 的最长公共前缀，要再打一个字符 cache 才能确定 $w_i$。

考虑按照 dfs 序 dp，$f_x$ 表示当前加入 cache 的字典序最大的单词为 $x$ 时的最大值，转移为 $f_y=\max(f_x+((dp_y-dp_{\operatorname{LCA}(x,y)}-1)\times a-b)\times c_y$

为了方便转移，**我们可以在考虑完 $x$ 子树后将 $x$ 子树内的最大值更新给 $x$ 的父亲，求值时从祖先转移过来**，也就是从 $x$ 先转移到 $\operatorname{LCA}(x,y)$ 再转移到 $y$。

容易用李超树优化转移，因为每个点只会在到达和离开时改变某个 $f_x$ 的值，所以总共加入的直线是 $O(n)$ 个的，时间复杂度 $O(n\log V)$。

参考代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,V=1e4;
typedef long long ll;
int n,a,b,c[N],dp[N],cv,tr[N];
vector<int>e[N];
ll f[N],ans;
struct line{
	ll a,b;
}va[N<<1];
inline ll W(int u,int x){
	return 1ll*va[u].a*x+va[u].b;
}
void ins(int k,int l,int r,int x){
	if(!tr[k]||W(tr[k],l)<=W(x,l)&&W(tr[k],r)<=W(x,r))return tr[k]=x,void();
	if(W(tr[k],l)>=W(x,l)&&W(tr[k],r)>=W(x,r))return;
	int mid=l+r>>1;
	if(W(tr[k],mid)<W(x,mid))swap(tr[k],x);
	if(W(tr[k],l)<W(x,l))ins(k<<1,l,mid,x);
	else ins(k<<1|1,mid+1,r,x);
}
ll query(int k,int l,int r,int x){
	if(!tr[k])return 0;
	int mid=l+r>>1;
	if(x<=mid)return max(W(tr[k],x),query(k<<1,l,mid,x));
	else return max(W(tr[k],x),query(k<<1|1,mid+1,r,x));
}
void add(int x){
	va[++cv]={-1ll*(dp[x]+1)*a,f[x]};
	ins(1,0,V,cv);
}
void dfs(int x){
	ans+=1ll*dp[x]*a*c[x];
	f[x]=max(f[x],query(1,0,V,c[x])+(1ll*dp[x]*a-b)*c[x]);
	add(x);
	for(auto v:e[x]){
		dp[v]=dp[x]+1;
		dfs(v);
		if(f[v]>f[x])f[x]=f[v],add(x);
	}
}
int main(){
	scanf("%d%d%d",&n,&a,&b);
	for(int i=1,x,y;i<=n;++i){
		scanf("%d%d",&c[i],&x);
		while(x--){
			scanf("%d",&y);
			e[i].push_back(y);
		}
	}
	dfs(1);
	printf("%lld\n",ans-f[1]);
	return 0;
}
```
