[My blog](https://www.cnblogs.com/lewisak)
# 题解
考虑到这道题的 $n,m$ 值都非常小，可以**预处理出每个空地到每个门的最短路**，之所以不只找最近的门是因为可能会有门“排长队”反而不优。

然后这种最优问题的一个常见解决方法就是**二分需要的时间**然后判断是否可行。

于是我们就考虑建图，但是一个问题是一秒只能有一个人进门处理很麻烦，所以考虑**对门按时间拆点**。

* 每个门拆出的点**对下一时刻连容量无限边**来模拟人们“等待”排队。

* 每个门拆出的点**对汇点连一条容量为 1 的边**来模拟每秒只能一秒只能有一个人进门。

接着让每个空地向每个能在当前限制时间内到达的门的对应时刻连**容量为无限**的边。

最后从源点向每个空地连边图就建好了。

最大流如果等于总人数就是能在限制时间内让所有人逃出。
# 代码（ISAP）
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace kong{bool st;}
namespace zhu{
int fx[10]={0,0,1,-1};
int fy[10]={1,-1,0,0};
int n,m,k,tot=1,head[1001000],lead[1001000],s,t,dis[220][220][220],dep[1001000],gap[1001000],cnt,all[100100],num,bian[220][220],inf;
char ch[220][220];
queue<int> q;
int id(int x,int y){
	return x*(m+1)+y;
} 
struct{
	int nxt,to,w;
}e[2002000];
void bfs(){
	while(!q.empty()) q.pop();
	q.push(t);
	dep[t]=1;
	gap[1]++;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to;
			if(!dep[v]){
				dep[v]=dep[x]+1;
				q.push(v);
				gap[dep[v]]++;
			}
		}
	}
}
int dfs(int x,int flow){
	if(x==t||flow==0) return flow;
	int rest=flow;
	for(int i=lead[x];i&&rest;i=e[i].nxt){
		lead[x]=i;
		int v=e[i].to,w=e[i].w;
		if(dep[x]==dep[v]+1&&w>0){
			int t=dfs(v,min(rest,w));
			rest-=t;
			e[i].w-=t;
			e[i^1].w+=t;
		}
	}
	if(rest){
		gap[dep[x]]--;
		if(!gap[dep[x]]){
			dep[s]=t+1;
		}
		dep[x]++;
		gap[dep[x]]++;
	}
	return flow-rest;
}
int ISAP(){
	int ans=0;
	memset(dep,0,sizeof(dep));
	memset(gap,0,sizeof(gap));
	bfs();
	while(dep[s]<=t){
		for(int i=1;i<=t;i++){
			lead[i]=head[i];
		}
		ans+=dfs(s,1e18);
	}
	return ans;
}
void add(int u,int v,int w){
//	cout<<u<<' '<<v<<' '<<w<<'\n';
	e[++tot]={head[u],v,w};
	head[u]=tot;
	e[++tot]={head[v],u,0};
	head[v]=tot;
	return;
}
queue<pair<int,int>> qq;
void bfs(int id,int x,int y){
	while(!qq.empty()) qq.pop();
	qq.push({x,y});
	dis[id][x][y]=0;
	while(!qq.empty()){
		int x=qq.front().first,y=qq.front().second;
		qq.pop();
		for(int i=0;i<4;i++){
			int tx=x+fx[i],ty=y+fy[i];
			if(tx>n||tx<=0||ty>m||ty<=0||dis[id][tx][ty]!=inf||ch[tx][ty]!='.') continue;
			dis[id][tx][ty]=dis[id][x][y]+1;
			qq.push({tx,ty});
		} 
	}
	return;
}
bool check(int mid){
	memset(head,0,sizeof head);
	tot=1;
	s=num+cnt*mid+1,t=s+1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(ch[i][j]=='.'){
				add(s,bian[i][j],1);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			for(int k=1;k<=cnt;k++){
				if(ch[i][j]=='.'&&dis[k][i][j]<=mid){
					add(bian[i][j],num+(k-1)*mid+dis[k][i][j],1);
				}
			}
		}
	}
	for(int i=1;i<=cnt;i++){
		for(int j=1;j<=mid;j++){
			add((i-1)*mid+num+j,t,1);
			if(j!=mid){
				add((i-1)*mid+num+j,(i-1)*mid+num+j+1,1e18);
			}
		}
	}
	int t=ISAP();
//	cout<<t<<' '<<num<<'\n';
	return t==num;
}
string main(){
//	system("fc 1.txt 2.txt");
//	freopen("1.txt","w",stdout);
	cin>>n>>m;
	memset(dis,0x3f,sizeof dis);
	inf=dis[11][45][14];
	for(int i=1;i<=n;i++){
		cin>>(ch[i]+1);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(ch[i][j]=='D'){
				bfs(++cnt,i,j);
			}
			if(ch[i][j]=='.'){
				bian[i][j]=++num;
			}
		}
	}
//	for(int i=1;i<=cnt;i++){
//		cout<<i<<'\n';
//		for(int j=1;j<=n;j++){
//			for(int k=1;k<=m;k++){
//				if(ch[j][k]=='.')cout<<bian[i][j][k]<<' ';
//				else cout<<"- ";
//			}
//			cout<<'\n';
//		}
//		cout<<'\n';
//	}
	int l=1,r=1000;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)){
			r=mid-1;
		}
		else{
			l=mid+1;
		}
	}
	if(r==1000) cout<<"impossible";
	else cout<<r+1;
	return "随意贺，不要做。";
}
}
namespace kong{bool ed;double MB(){return (&st-&ed)/1048576.0;}}
signed main(){
	cerr<<zhu::main()<<' '<<kong::MB();
	return 0;
}
```
