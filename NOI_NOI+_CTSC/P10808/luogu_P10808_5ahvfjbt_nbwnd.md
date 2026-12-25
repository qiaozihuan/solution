### Solution

显然要容斥，这个东西比较套路地想到使用莫比乌斯函数进行容斥即可。

这个东西你不用对方案容斥，你发现它是带权的，所以你可以直接考虑对 $b$ 容斥即可。

如何容斥？

我们设 $f(i)$ 表示 $\gcd$ 恰好为 $i$ 的方案数，$g(i)$ 表示 $\gcd$ 为 $i$ 因数的方案数的和。

容易得到：
$$
g(x)=\sum_{d|x} f(d)
$$
貌似没啥用，我们容易求得的是 $g$，不过这类似于莫比乌斯反演的形式，我们沿着这个形式表示一下 $f$：

$$
f(x)=\sum_{d|x} f(d) [\frac{x}{d}=1]\\
=\sum_{d|x} f(d) \sum_{p|\frac{x}{d}} \mu(p)\\
=\sum_{p|x} \mu(p) \sum_{d|\frac{x}{p}} f(d)\\
=\sum_{p|x} \mu(p) g(\frac{x}{p})
$$
发现现在就等于没有 $\gcd$ 的限制了，我们只需要知道每个因子的答案就可以了。

不妨设 $f_{u,j}$ 表示以 $u$ 为根以 $j$ 为最大值的答案，我们列出转移：
$$
f_{u,j}=f_{u,j}+f_{v,j}+(f_{u,j}\sum_{i=1}^j f_{v,i})+(f_{v,j}\sum_{i=1}^{j-1}f_{u,i})
$$
直接用线段树，在合并的时候记录一下合并的前缀和就可以了。

不妨直接枚举因数，然后把存在这个因数的位置全部提出来，然后建一棵虚树，这显然是调和级数的。

最后的复杂度就是 $O(n\ln n\log n)$。

:::info[Code]
```cpp
struct node
{
	int f,g;
	int lazy;
	int ls,rs;
}t[N<<2];
int cnt;
int n,K,limit;
int a[N],b[N];
int dfn[N],dep[N],tim;
int fa[N][21];
vector<int> mp[N];
int h[N],to[N],ne[N],idx=0;
int stk[N],top;
bool fl[N];
int rt[N];
int pre[N];

void add(int u,int v)
{
	to[++idx]=v;
	ne[idx]=h[u];
	h[u]=idx;
}

bool cmp(int x,int y)
{
	return dfn[x]<dfn[y];
}

int get_lca(int u,int v)
{
	if(dep[u]<dep[v]) swap(u,v);
	int delta=dep[u]-dep[v];
	for(int i=__lg(delta);i>=0;i--)
		if(dep[fa[u][i]]>=dep[v])
			u=fa[u][i];
	if(u==v) return u;
	delta=dep[u];
	for(int i=__lg(delta);i>=0;i--)
		if(fa[u][i]!=fa[v][i])
			u=fa[u][i],v=fa[v][i];
	return fa[u][0];
}

void dfs(int u,int f)
{
	fa[u][0]=f;
	dep[u]=dep[f]+1;
	dfn[u]=++tim;
	// cerr<<u<<" "<<dfn[u]<<endl;
	for(int i=1;i<=20;i++)
		fa[u][i]=fa[fa[u][i-1]][i-1];
	for(int i=h[u];i!=-1;i=ne[i])
	{
		int v=to[i];
		if(v==f) continue;
		dfs(v,u);
	}
}

void push_up(int k)
{
	t[k].f=(t[lson].f+t[rson].f)%mod;
	t[k].g=(t[lson].g+t[rson].g)%mod;
}

void push_down(int k)
{
	if(!t[k].lazy) return;
	if(lson)
	{
		t[lson].f=(t[lson].f+t[lson].f*t[k].lazy%mod)%mod;
		t[lson].g=(t[lson].g+t[lson].g*t[k].lazy%mod)%mod;
		t[lson].lazy=(t[lson].lazy+t[k].lazy+t[lson].lazy*t[k].lazy%mod)%mod;
	}
	if(rson)
	{
		t[rson].f=(t[rson].f+t[rson].f*t[k].lazy%mod)%mod;
		t[rson].g=(t[rson].g+t[rson].g*t[k].lazy%mod)%mod;
		t[rson].lazy=(t[rson].lazy+t[k].lazy+t[rson].lazy*t[k].lazy%mod)%mod;
	}
	t[k].lazy=0;
}

void update(int &k,int l,int r,int loc)
{
	if(!k) k=++cnt;
	if(l==r)
	{
		t[k].f=1;
		t[k].g=(l%K==0);
		return;
	}
	int mid=(l+r)>>1;
	if(loc<=mid) update(lson,l,mid,loc);
	else update(rson,mid+1,r,loc);
	push_up(k);
}

int merge(int x,int y,int l,int r,int prex,int prey)
{
	if(!x||!y)
	{
		if(x)
		{
			t[x].f=(t[x].f+t[x].f*prey%mod)%mod;
			t[x].g=(t[x].g+t[x].g*prey%mod)%mod;
			t[x].lazy=(t[x].lazy+prey+t[x].lazy*prey%mod)%mod;
			return x;
		}
		if(y)
		{
			t[y].f=(t[y].f+t[y].f*prex%mod)%mod;
			t[y].g=(t[y].g+t[y].g*prex%mod)%mod;
			t[y].lazy=(t[y].lazy+prex+t[y].lazy*prex%mod)%mod;
			return y;
		}
		return x;
	}
	if(l==r)
	{
		t[x].f=(t[x].f+t[y].f+t[x].f*t[y].f%mod+t[x].f*prey%mod+t[y].f*prex%mod)%mod;
		t[x].g=t[x].f*(l%K==0);
		return x;
	}
	push_down(x),push_down(y);
	int mid=(l+r)>>1;
	int resx=(prex+t[t[x].ls].f)%mod,resy=(prey+t[t[y].ls].f)%mod;
	t[x].ls=merge(t[x].ls,t[y].ls,l,mid,prex,prey);
	t[x].rs=merge(t[x].rs,t[y].rs,mid+1,r,resx,resy);
	push_up(x);
	return x;
}

void get(int u,int f)
{
	if(fl[u]) update(rt[u],1,n,a[u]);
	for(auto v:mp[u])
	{
		if(v==f) continue;
		get(v,u);
		rt[u]=merge(rt[u],rt[v],1,n,0,0);
	}
	// cerr<<"get "<<u<<" "<<t[rt[u]].g<<endl;
	pre[u]=(pre[u]+t[rt[u]].g*b[limit]%mod)%mod;
	pre[f]=(pre[f]-t[rt[u]].g*b[limit]%mod+mod)%mod;
}

void build()
{
	sort(stk+1,stk+top+1,cmp);
	for(int i=1;i<top;i++)
	{
		// cerr<<stk[i]<<" "<<stk[i+1]<<" lca is "<<get_lca(stk[i],stk[i+1])<<endl;
		stk[top+i]=get_lca(stk[i],stk[i+1]);
	}
	top=(top<<1)-1;
	sort(stk+1,stk+top+1,cmp);
	top=unique(stk+1,stk+top+1)-stk-1;
	// cerr<<limit<<endl;
	for(int i=2;i<=top;i++)
	{
		int lca=get_lca(stk[i],stk[i-1]);
		mp[stk[i]].push_back(lca);
		mp[lca].push_back(stk[i]);
		// cerr<<lca<<" "<<stk[i]<<endl;
	}
	get(stk[1],0);
	for(int i=1;i<=cnt;i++) 
	{
		t[i].f=t[i].g=0;
		t[i].ls=t[i].rs=0;
		t[i].lazy=0;
	}
	cnt=0;
	for(int i=1;i<=top;i++)
	{
		mp[stk[i]].clear();
		rt[stk[i]]=0;
		fl[stk[i]]=0;
	} 
	top=0;
}

void get_ans(int u)
{
	for(int i=h[u];i!=-1;i=ne[i])
	{
		int v=to[i];
		if(v==fa[u][0]) continue;
		get_ans(v);
		pre[u]=(pre[u]+pre[v])%mod;
	}
}

signed main()
{
	memset(h,-1,sizeof h);
	cin>>n>>K;
	for(int i=1;i<n;i++)
	{
		int u,v;
		cin>>u>>v;
		add(u,v),add(v,u);
	}
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	dfs(1,0);
	for(int i=1;i<=n;i++)
	{
		for(int j=i;j<=n;j+=i)
		{
			if(i!=j) b[j]=(b[j]-b[i]+mod)%mod;
			stk[++top]=j;
			fl[j]=1;
		}
		limit=i;
		build();
	}
	get_ans(1);
	for(int i=1;i<=n;i++) cout<<pre[i]<<" ";
	cout<<endl;
	return 0;
}
```
:::
