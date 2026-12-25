场上唯一过掉的题，还是拖队友后退了。

首先看到这个奇怪问题我们直接想到 flow，我们需要把所有 $d_i \ne 1$ 的节点划分到两个 $S,T$，场上的时候认为对于 DAG 的处理应该是类似于 recall 直接当成一个黑箱，虽然这个不对但我们先这样考虑。

对于一个 $d_i=1$，我们把能连接到其的 $d_i\ne 1$ 的点分别称作 $X$ 集，然后我们希望 $X$ 集内部一旦有不同集合的就有 $a_i$ 的代价，我们把 $i$ 拆成 $in_i,out_i$，然后我们连边 $(X,in_i,\inf),(in_i,out_i,a_i),(out_i,X,\inf)$，这样我们就可以以总计 $O(n^2)$ 条边来处理这个影响。

然后还有修改 $d_i\ne 1$ 的节点的状态的代价，对于 $d_i=0$，我们建边 $(S,i,a_i)$，表示我们初始在 $S$ 集合，把这个点修改到 $T$ 就会产生 $a_i$ 的代价，否则建边 $(i,T,a_i)$，道理是一样的。

这样直接跑 dinic 就能做到 $O(n^2\sqrt n)$ 的复杂度，然而这个复杂度是过不去的。

我们处理 DAG 这个黑箱，把每个点都拆分成 $in,out$ 两个点，对于一条边 $(u,v)$，连接 $(in_u,in_v,\inf),(out_v,out_u,\inf)$，这样我们可以保留原来 DAG 的连通性。

这个东西还需要打个补丁，对于 $d_i\ne 1$ 的节点，因为 $in_i,out_i$ 需要被划到同样的集合，我们需要建边 $(in_i,out_i,\inf),(out_i,in_i,\inf)$。

这样复杂度是跑 $O(m+n)$ 条边 $O(n)$ 个点的图的 dinic 的复杂度，理论上界超过 $O(n^2\sqrt n)$，实际上跑的很快，可以通过此题。
```
const int N=1e4+5,M=1e7+5;
const int inf=1e9;
int n,m,s,t;
int h[N],e[M],ne[M],idx;
int f[M];
void add(int a,int b,int c){
	e[idx]=b,ne[idx]=h[a],f[idx]=c,h[a]=idx++;
	e[idx]=a,ne[idx]=h[b],f[idx]=0,h[b]=idx++;
}
queue<int> q;
int d[N],cur[N];
bool bfs(){
	while(!q.empty())q.pop();
	memset(d,-1,sizeof d);
	q.push(s); d[s]=0; cur[s]=h[s];
	int tot=0;
	while(!q.empty()){
		int u=q.front(); q.pop();
		tot++;
		for(int i=h[u];~i;i=ne[i]){
			int v=e[i];
			if(f[i] && d[v]==-1){
				d[v]=d[u]+1; cur[v]=h[v];
				q.push(v);
				if(v==t)return true;
			}
		}
	}
	return false;
}
int find(int u,int lim){
	if(u==t)return lim;
	int flow=0;
	for(int i=cur[u];~i && flow<lim;i=ne[i]){
		cur[u]=i;
		int v=e[i];
		if(f[i] && d[v]==d[u]+1){
			int tmp=find(v,min(f[i],lim-flow));
			if(!tmp)d[v]=-1;
			else{
				f[i]-=tmp;
				f[i^1]+=tmp;
				flow+=tmp;
			}
		}
	}
	return flow;
}
int dinic(){
	int res=0,flow;
	while(bfs())while(flow=find(s,inf))res+=flow;
	return res;
}
int tp[N],a[N];
int main(){
	memset(h,-1,sizeof h);
	n=read(),m=read();
	for(int i=1;i<=n;i++)tp[i]=read();
	for(int i=1;i<=n;i++)a[i]=read(); 
	s=2*n+1,t=2*n+2;
	for(int i=1;i<=n;i++){
		if(tp[i]== 0)add(s,2*i-1,a[i]),add(2*i,2*i-1,inf),add(2*i-1,2*i,inf);
		if(tp[i]== 1)add(2*i  ,t,a[i]),add(2*i,2*i-1,inf),add(2*i-1,2*i,inf);
		if(tp[i]==-1)add(2*i-1,2*i,a[i]);
	}
	for(int i=1;i<=m;i++){
		int u=read(),v=read();
		add(2*u-1,2*v-1,inf);
		add(2*v  ,2*u  ,inf);
	}
	printf("%d\n",dinic());
	return 0;
}
//  Think twice,code once
```
