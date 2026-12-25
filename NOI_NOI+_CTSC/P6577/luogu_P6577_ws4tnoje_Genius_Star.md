### KM 算法：

先给出一些**定义**：

- **顶标**：

  - 全称为**顶点标记值**。

  - 记左部点 $i$ 的**顶标**为 $lx_i$，右部点 $j$ 的**顶标**为 $ly_j$。

  - 若存在 $i \to j$ 这条边，那么**顶标**要满足 $lx_i+ly_j \ge w(i,j)$，其中 $w(i,j)$ 表示 $i \to j$ 的边权。

- **相等子图**：

  - 满足 $lx_i+ly_j=w(i,j)$ 的边构成的子图。

------

首先有一个**定理**：

- 若相等子图中存在**完美匹配**，则这个完美匹配就是二分图的**带权最大完美匹配**。

------

给出如下**证明**：

- 若相等子图存在**完美匹配**，那么此时的边权之和为：

$$\sum_{i=1}^n lx_i + ly_i$$

- 对于其它**非相等子图**的**完美匹配**，那么边权之和为：

$$\sum_{i=1}^n w(u_i,v_i)$$

- 又因为 $lx_{u_i}+ly_{v_i} \ge w(u_i,v_i)$，则必满足：

$$\sum_{i=1}^n lx_i + ly_i \ge \sum_{i=1}^n w(u_i,v_i)$$

-------

应用上述的定理，我们将问题转化为：

- 求一组**合适**的顶标，使得相等子图存在完美匹配。

如何求顶标是一个问题，考虑初始时：

- 令 $lx_i = \max\limits_{(i,x) \in E} w(i,x),ly_j=0$。

然后仿照找最大匹配的方法，即跑一遍匈牙利。

此时对于边 $i \to j$ 若不满足 $lx_i + ly_j = w(i,j)$，则该边不是相等子图里的边，就处于**封印**状态，不能走。

若当前左部点找到了匹配，则继续考虑下一个左部点；若未找到匹配则说明当前相等子图已经**无法找到**完美匹配，于是我们考虑**调整**顶标。

------

设当前没找到匹配的点为 $u$，注意到从 $u$ 开始走**交错路**可以到达部分的左部点。

将这些路径提出来可以得到一棵树，我们称之为**交错树**。

定义在交错树上的左/右部点分别为点集 $S,T$，不在交替树上的点集为 $S^′,T^′$。

交替树有这样两个**性质**：

- 一定没有 $S \to T^′$ 的边；不然交替树会**增长**或者找到**增广路**。

- $S^′ \to T$ 的边一定是**非匹配边**；否则该左部点将可以被 $u$ 走到，从而成为 $S$ 中的点。

-------

现在考虑**调整**操作：令 $S$ 中的顶标都减 $a$，$T$ 中的顶标都加 $a$。

此时会造成以下这些**效果**：

- 对于 $S \to T$ 的边：$lx_i - a + ly_j +a = lx_i + ly_j$，那么**不受影响**。

- 对于 $S^′ \to T^′$ 的边：点的顶标值**不变**。

- 对于 $S^′ \to T$ 的边：顶标和**增大**，可能会有边被移出相等子图。

- 对于 $S \to T^′$ 的边：顶标和**减少**，可能会有边加入相等子图。

现在我们需要找到一个**合适**的 $a$，需要使得我们做完这次操作后仍然对于**所有边**有 $lx_i + ly_j \ge w(i,j)$。

因为效果 $1,2,3$ 的每条边的顶标和都不会**下降**，则我们只需要考虑效果 $4$；注意到会使得原来顶标和由 $lx_i + ly_j$ 变为 $lx_i - a + ly_j$。

那么若要满足 $lx_i - a + ly_j \ge w(i,j)$，那么 $a$ 的值最小为 $lx_i + ly_j - w(i,j)$。

则 $a$ 的**最小取值**为：

$$\min\limits_{i \in S,j \in T^′,(i,j) \in E} lx_i + ly_j - w(i,j)$$

-----

还需要考虑有**新的边**加入，即有新的 $T^′$ 中的点加入：

- 如果其是**未匹配点**，则我们已经找到了一条**增广路**。

- 如果已经与 $S^′$ 中的点匹配了，那么交替树还可以经过此点**继续扩大**，我们继续重复刚才的过程即可。

可以发现，在最多 $n$ 次操作后，我们一定可以找到一个**未匹配点**，于是此时匹配完成，继续考虑下一个左部点即可。

跑匈牙利的时候还需要维护一个：

$$s_i = \min\limits_{i \in T^′,j \in S, (i,j) \in E} lx_i + ly_j - w(i,j)$$

最后求 $a$ 的时候找到 $T^′$ 中 $s$ 的**最小值**即可，不需要遍历所有边。

------

对于有**删边**的情况，不用考虑，因为不会影响到交替树。

-----

有 $n$ 个左部点，交替树最多增加到 $n$ 个点，每次匈牙利最多跑 $n^2$，总时间复杂度为 $O(N^4)$。

### `dfs` 代码：

```cpp
ll n,m,u,v,w,ans;
ll s[N],a[N],b[N],lx[N],ly[N];
bool fx[N],fy[N]; 
vector<pair<ll,ll>> E[N];
inline void add(ll u,ll v,ll w){
	E[u].push_back({v,w});
}
inline bool dfs(ll u){
	fx[u]=1;
	for(auto t:E[u]){
		ll v=t.first,w=t.second;
		if(!fy[v]){
			if(lx[u]+ly[v]==w){
				fy[v]=1;
				if(!a[v]||dfs(a[v])){
					ans-=b[v];
					a[v]=u,b[v]=w;
					ans+=b[v];
					return 1;
				}
			}
			else
			  s[v]=min(s[v],lx[u]+ly[v]-w);
		}
	}
	return 0;
}
inline void KM(){
	full(lx+1,lx+n+1,-INF);
	full(ly+1,ly+n+1,0);
	for(int u=1;u<=n;u++)
	  for(auto t:E[u])
	    lx[u]=max(lx[u],t.second);
	for(int i=1;i<=n;i++){
		while(1){
			full(fx+1,fx+n+1,0);
			full(fy+1,fy+n+1,0);
			full(s+1,s+n+1,INF);
			if(dfs(i))
			  break;
			ll a=INF;
			for(int j=1;j<=n;j++)
			  if(!fy[j])
			    a=min(a,s[j]);
			for(int j=1;j<=n;j++){
				if(fx[j])
				  lx[j]-=a;
				if(fy[j])
				  ly[j]+=a;
			}
		}
	}
}
```

-----

考虑优化。

因为每次会遍历大量**重复的信息**，不需要每次都跑匈牙利。

考虑 `bfs`，先令 $a_0 = u$，然后将 $0$ 加入队列，表示要将**队头的顶点**进行增广。

设 $x$ 为队头，找到其匹配的左部点 $u=a_x$，然后遍历所有与 $u$ 相连的点 $v$。

- 若 $s_v < lx_u + ly_v - w(u,v)$，则需要更新 $s_v$，然后需要**记录交替树**，即令 $fa_v = u$。

- 若 $s_v < a$，则更新 $a = s_v,id=v$。

先将顶标进行调整，然后需要令 $s_i \to s_i - a$。

再将 $id$ 加入队列，表示下一次从 $id$ 寻找增广路。

若最后的 $id$ 没有匹配的，那么利用 $fa$ 进行**回溯**，将匹配边与非匹配边**调换**一下即可。

因为队列中每个点至多加入一次，每个点最多要遍历其它所有点寻找 $id$，则总时间复杂度为 $O(N^3)$。

**注意需要先补成完全图。**

### `bfs` 代码：

```cpp
ll n,m,u,v,w,ans;
ll s[N],a[N],lx[N],ly[N],fa[N];
ll W[N][N];
bool f[N]; 
inline void bfs(ll h){
	ll x=0,u=0,id=0,t;
	a[x]=h;
	while(a[x]){
		f[x]=1;
		u=a[x];
		t=INF;
		for(int v=1;v<=n;v++){
			if(f[v])
			  continue;
			if(s[v]>lx[u]+ly[v]-W[u][v]){
				s[v]=lx[u]+ly[v]-W[u][v];
				fa[v]=x;
			}
			if(s[v]<t){
				t=s[v];
				id=v;
			}
		}
        for(int i=0;i<=n;i++){
        	if(f[i]){
        		lx[a[i]]-=t;
				ly[i]+=t;
			}
            else
			  s[i]-=t;
		}
		x=id;
	}
	while(x){
		a[x]=a[fa[x]];
		x=fa[x];
	}
}
inline void KM(){
	full(a+1,a+n+1,0);
	full(lx+1,lx+n+1,0);
	full(ly+1,ly+n+1,0);
	for(int i=1;i<=n;i++){
		full(f+1,f+n+1,0);
		full(fa+1,fa+n+1,0);
		full(s+1,s+n+1,INF);
		bfs(i);
	}
	for(int i=1;i<=n;i++)
	  ans+=W[a[i]][i];
}
int main(){
//	freopen("A.in","r",stdin);
//	freopen("A.out","w",stdout);
	n=read(),m=read();
	for(int i=1;i<=n;i++)
	  full(W[i]+1,W[i]+n+1,-INF);
	while(m--){
		u=read(),v=read(),w=read();
		W[u][v]=w;
	}
	KM();
	write(ans);
	putchar('\n');
	for(int i=1;i<=n;i++){
		write(a[i]);
		putchar(' ');
	}
	return 0;
}
```
