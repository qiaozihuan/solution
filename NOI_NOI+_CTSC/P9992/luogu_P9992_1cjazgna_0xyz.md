比较厉害的一道题！

题面询问集合 $\{N(w',d')|N(w',d')\subset N(w,d)\}$ 的大小。假设 $w$ 的深度是 $d_w$，它子树内最深的点深度是 $h_w$。因为 $\forall x,y\ge h_w$，$N(w,x)=N(w,y)$，而且集合内元素不重复，所以它们在答案中只能造成 $1$ 的贡献。

那么我们不难发现只有满足 $w'$ 在 $w$ 的子树内，才会有 $\max(0,\min(d_w+d,h_{w'})+1-d_{w'})$ 的贡献。我们枚举 $w'$，将 $dfn$ 一维扫描线，然后分类讨论后维护：

$$\begin{aligned}s(w,d)&=\sum\limits_{\min(d_w+d,h_{w'})\ge d_{w'}}\min(d_w+d,h_{w'})+1-d_{w'}\\&=\sum\limits_{d_w+d\ge h_{w'}\ge d_{w'}}h_{w'}+1-d_{w'}+\sum\limits_{d_{w'}\le d_w+d<h_{w'}}d_w+d+1-d_{w'}\\&=\sum\limits_{d_w+d\ge h_{w'}}h_{w'}+1-d_{w'}+\sum\limits_{d_{w'}\le d_w+d}d_w+d+1-d_{w'}-\sum\limits_{d_w+d\ge h_{w'}}d_w+d+1-d_{w'}\\&=\sum\limits_{d_w+d\ge h_{w'}}h_{w'}-d_{w}-d+\sum\limits_{d_{w'}\le d_w+d}d_w+d+1-d_{w'}\end{aligned}$$

我们将与 $w$ 无关的部分用树状数组 $A$ 处理，有关的部分用树状数组 $B$ 处理，具体做法就是单点加的时候只计算系数，然后查询的时候再乘上 $d_w+d$。

时间复杂度 $O(n\log n)$。

```cpp
typedef long long ll;
const int _=11e5;
int n,m,in[_],c,ou[_],d[_],f[_],h[_],p[_];
ll s[_];
vector<int>e[_];
struct Q{int a,b,c;};
vector<Q>q[_];
struct bit{
	ll c[_];
	void add(int x,int k){
		for(;x<_;x+=x&-x)c[x]+=k;
	}
	ll sum(int x){
		ll r=0;
		for(;x;x-=x&-x)r+=c[x];
		return r;
	}
}A,B;
void dfs(int x){
	in[x]=++c;p[c]=x;h[x]=d[x]=d[f[x]]+1;
	for(auto y:e[x])dfs(y),h[x]=max(h[x],h[y]);
	ou[x]=c;
}
int main(){
	read(n);read(m);
	for(int i=2;i<=n;i++)read(f[i]),e[f[i]].push_back(i);
	dfs(1);
	for(int i=1,x,y;i<=m;i++){
		read(x);read(y);
		q[in[x]-1].push_back({d[x]+y,i,-1});
		q[ou[x]].push_back({d[x]+y,i,1});
	}
	for(int i=1;i<=n;i++){
		A.add(h[p[i]],h[p[i]]);
		A.add(d[p[i]],1-d[p[i]]);
		B.add(h[p[i]],-1);
		B.add(d[p[i]],1);
		for(auto j:q[i])s[j.b]+=1ll*j.c*(A.sum(j.a)+1ll*j.a*B.sum(j.a));
	}
	for(int i=1;i<=m;i++)write(s[i]);
	flushout();
	return 0;
} 
```
