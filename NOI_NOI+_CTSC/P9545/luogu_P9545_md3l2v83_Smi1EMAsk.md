如果直接跑最大流死完了，考虑转成最小割怎么做。
直接贪心还是太超模了，考虑最小割的基础定义。

即为将 $\{1,2,\dots,n\}$ 划分为 $S,T$ 两个集合，最小割即为 $\sum_{u\in S}\sum _{v\in T} cap(u,v)$，在此问题中即为将 $\{s_1,s_2,\dots,s_k\}$ 划分进 $S$，$t$ 划分进 $T$，将该式记为 $value(S,T)$。

考虑一个点从 $T$ 划分到 $S$ 的代价，记为 $cost(u)$，则有：
$$\begin{align*}
  cost(u) &= \sum_{i\in T} cap(u,i)-\sum_{i\in S} cap(i,u) \\
    &= \sum_{i\in T} cap(u,i)-(|S|-\sum_{i\in S} cap(u,i)) \\
    &= out_u-|S|
\end{align*}
$$

发现只和 $u$ 的出度和 $|S|$ 有关，因此每次选择出度最小的点即可。
具体实现就是对出度排序，查询可以做到线性，复杂度 $O(n^2+nm)$。
```cpp
const int N=3010;
	
	int n,m,p[N],out[N];
	bool vis[N],G[N][N];
	char s[N];
	
	bool cmp(int x,int y){
		return out[x]<out[y];
	}
	
	void Main(){
		n=rd,m=rd;
		for(int i=1;i<=n;i++){
			scanf("%s",s+1);
			for(int j=1;j<=n;j++)
				G[i][j]=s[j]-'0',out[i]+=G[i][j];
		}
		for(int i=1;i<=n;i++) p[i]=i;
		sort(p+1,p+n+1,cmp);
		while(m--){
			int T=rd,k=rd,S,now=0;
			fill(vis+1,vis+n+1,0);
			for(int i=1;i<=k;i++){
				S=rd,now+=out[S]-(i-1);
				vis[S]=1;
			}vis[T]=1;
			int ans=now;
			for(int i=1;i<=n;i++){
				int u=p[i];
				if(vis[u]) continue;
				now+=out[u]-k,k++;
//				cout<<u<<' '<<now<<endl;
				ans=min(ans,now);
			}
			cout<<ans<<endl;
		}
	}
```
