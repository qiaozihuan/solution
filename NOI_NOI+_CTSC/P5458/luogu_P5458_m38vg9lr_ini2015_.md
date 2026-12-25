完全不会网络流。

考虑把三维坐标 $(x,y,z)$ 转为二维坐标 $(x-z,y-z)$，便于处理。

然后你发现一个事情，对于一个共振，我们发现无论如何其都会以一个能量源为中心，并且考虑 $x+y\bmod 3$ 作为一个点的特征量，一个共振一定是由一个特征量为 $1$ 的点、一个特征量为 $2$ 的点和一个能量源构成的。

考虑进行 flow 建模，对于每个特征量为 $1$ 的点，令 $S$ 向其连边，其向附近的能量源连边，对于每个特征量为 $2$ 的点，由附近的能量源向其连边，其向 $T$ 连边，我们相当于要删除最小代价的点集，使得 $S$ 与 $T$ 是断开的。

由于是删点，我们套路地把拆点去做，这样答案就是最小割了，直接跑 dinic 即可。

话说早年 flow 题数据范围都开 $5\times 10^4$ 的？
```
const int N=1e5+5,M=N*10,inf=1e9;
int n,m,s,t,T,tot;
map<pii,db> v;
map<pii,int> id;
int h[N],e[M],ne[M],idx;
db f[M];
void add(int a,int b,db c){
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
			if((f[i]>0.001) && d[v]==-1){
				d[v]=d[u]+1; cur[v]=h[v];
				q.push(v);
				if(v==t)return true;
			}
		}
	}
	return false;
}
db find(int u,db lim){
	if(u==t)return lim;
	db flow=0;
	for(int i=cur[u];~i && flow+0.01<lim;i=ne[i]){
		cur[u]=i;
		int v=e[i];
		if((f[i]>0.01) && d[v]==d[u]+1){
			db tmp=find(v,min(f[i],lim-flow));
			f[i]-=tmp;
			f[i^1]+=tmp;
			flow+=tmp;
			if(tmp<0.01)d[v]=-1;
		}
	}
	return flow;
}
db dinic(){
	db res=0,flow;
	while(bfs())while((flow=find(s,inf))>0.01)res+=flow;
	return res;
}
int main(){
	memset(h,-1,sizeof h);
	n=read();
	db sum=0;
	for(int i=1;i<=n;i++){
		int x=read(),y=read(),z=read(); db c=read();
		x-=z,y-=z; if((x+y+99999)%3==0)c=1.1*c;
		sum+=c;
		v[mkp(x,y)]+=c;
		int& t=id[mkp(x,y)];
		if(!t)t=++tot;
	}
	s=2*tot+1,t=2*tot+2;
	for(auto e:id){
		pii p=e.fi;
		int u=e.se,val=(p.fi+p.se+99999)%3;
		if(val==0){
			int dx[]={1,0,-1,0,1,-1};
			int dy[]={0,-1,0,1,1,-1};
			for(int k=0;k<6;k++){
				int nx=p.fi+dx[k];
				int ny=p.se+dy[k];
				if(id.find(mkp(nx,ny))!=id.end()){
					int v=id[mkp(nx,ny)];
					if((nx+ny+99999)%3==1)add(2*v,2*u-1,inf);
					else add(2*u,2*v-1,inf);
				}
			}
		}
		if(val==1)add(s,2*u-1,inf);
		if(val==2)add(2*u  ,t,inf);
		add(2*u-1,2*u,v[p]);
	}
	printf("%.1lf",sum-dinic());
}
```
