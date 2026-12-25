题目要求让每一处空格都能被激光覆盖。

首先从每一个激光发射器出发，走横竖两个方向，看它的路径能覆盖那些空格，以及是否会击中其他发射器。如果击中则标记不能选该方向。
```
void dfs(int id,int x,int y,int f,bool fx);
void move(int id,int x,int y,int f,bool fx){
	if(ma[x][y]=='.'){
		int d=bi[x][y];
		kd[d].push_back({id,fx});
		dfs(id,x,y,f,fx);
	}else if(ma[x][y]=='|'||ma[x][y]=='-'){
		if(fx==1){
			g[id].push_back(opp(id));
		}else{
			g[opp(id)].push_back(id);
		}
		vis[id][fx]=1;
	}else if(ma[x][y]=='\\'){
		dfs(id,x,y,-f,fx);
	}else if(ma[x][y]=='/'){
		if(f==1)f=-2;
		else if(f==2)f=-1;
		else if(f==-2)f=1;
		else if(f==-1)f=2;
		dfs(id,x,y,f,fx);
	}
}
void dfs(int id,int x,int y,int f,bool fx){
	if(f==0){//中间
		if(fx==1){
			move(id,x-1,y,1,fx);
			move(id,x+1,y,2,fx);
		}else{
			move(id,x,y-1,-1,fx);
			move(id,x,y+1,-2,fx);
		}
	}else if(f==1){//向上
		move(id,x-1,y,1,fx);
	}else if(f==2){//向下
		move(id,x+1,y,2,fx);
	}else if(f==-1){//向左
		move(id,x,y-1,-1,fx);
	}else{//向右
		move(id,x,y+1,-2,fx);
	}
}
```
考虑每一个空地会被那些激光发射器发出的激光覆盖。
显然最多有 $4$ 束激光击中同一个空地。分类讨论：
1. 如果没有激光击中，显然无解。
2. 如果被 $1$ 束激光击中，则该激光发射器只能选择该方向。
3. 如果被 $2$ 束激光击中，则至少有一个激光发射器要选择击中时的方向。
4. 如果被 $3$ 束激光击中，则其中必有两个激光发射器会相互攻击，需要去除它们。
5. 如果被4束激光击中，显然无解。

所以每个空地最多被 $2$ 个激光发射器击中，可以套 2-SAT 模板。
```
#include<bits/stdc++.h>
using namespace std;
const int N=2505;
int num,nu;
int tot,dfn[2*N],low[2*N],cnt,gro[2*N],ins[2*N];
stack<int>s;
vector<int>g[2*N];
vector<pair<int,int>>kd[N];
int opp(int x){
	return x>num?x-num:x+num;
}
void tarjan(int u){
	dfn[u]=low[u]=++tot;
	s.push(u);
	ins[u]=1;
	for(int v:g[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}else if(ins[v]){
			low[u]=min(low[u],dfn[v]);
		}
	}
	if(dfn[u]==low[u]){
		cnt++;
		while(s.top()!=u){
			gro[s.top()]=cnt;
			ins[s.top()]=0;
			s.pop();
		}
		gro[u]=cnt;
		ins[u]=0;
		s.pop();
	}
}
struct gun{
	int x,y;
}gun[N];
char ma[55][55];
bool vis[N][2];
int bi[55][55],b[55][55];
void dfs(int id,int x,int y,int f,bool fx);
void move(int id,int x,int y,int f,bool fx){
	if(ma[x][y]=='.'){
		int d=bi[x][y];
		kd[d].push_back({id,fx});
		dfs(id,x,y,f,fx);
	}else if(ma[x][y]=='|'||ma[x][y]=='-'){
		if(fx==1){
			g[id].push_back(opp(id));
		}else{
			g[opp(id)].push_back(id);
		}
		vis[id][fx]=1;
	}else if(ma[x][y]=='\\'){
		dfs(id,x,y,-f,fx);
	}else if(ma[x][y]=='/'){
		if(f==1)f=-2;
		else if(f==2)f=-1;
		else if(f==-2)f=1;
		else if(f==-1)f=2;
		dfs(id,x,y,f,fx);
	}
}
void dfs(int id,int x,int y,int f,bool fx){
	if(f==0){//中间
		if(fx==1){                           //竖直方向
			move(id,x-1,y,1,fx);
			move(id,x+1,y,2,fx);
		}else{								//水平方向
			move(id,x,y-1,-1,fx);
			move(id,x,y+1,-2,fx);
		}
	}else if(f==1){//向上
		move(id,x-1,y,1,fx);
	}else if(f==2){//向下
		move(id,x+1,y,2,fx);
	}else if(f==-1){//向左
		move(id,x,y-1,-1,fx);
	}else{//向右
		move(id,x,y+1,-2,fx);
	}
}
int main(){
	int t,c=0;
	cin>>t;
	while(t--){
		cout<<"Case #"<<++c<<": ";
		cnt=num=tot=nu=0;
		while(!s.empty())s.pop();
		for(int i=1;i<=54;i++){
			for(int j=1;j<=54;j++){
				b[i][j]=bi[i][j]=0;
			}
		}
		for(int i=1;i<=2*2504;i++){
			dfn[i]=low[i]=gro[i]=ins[i]=0;
			g[i].clear();
		}
		for(int i=1;i<=2504;i++){
			kd[i].clear();
			vis[i][0]=0;
			vis[i][1]=0;
		}
		int n,m;
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			ma[i][0]='#';
			ma[i][m+1]='#';
		}
		for(int i=1;i<=m;i++){
			ma[0][i]='#';
			ma[n+1][i]='#';
		}
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				char c;
				cin>>c;
				ma[i][j]=c;
				if(c=='.'){
					bi[i][j]=++nu;
				}
				if(ma[i][j]=='|'||ma[i][j]=='-'){
					gun[++num].x=i;
					gun[num].y=j;
					b[i][j]=num;
				}
			}
		}
		
		for(int i=1;i<=num;i++){
			int x=gun[i].x,y=gun[i].y;
			dfs(i,x,y,0,0);
			dfs(i,x,y,0,1);
		}
		bool f=0;
		for(int i=1;i<=nu;i++){
			if(kd[i].size()==0||kd[i].size()==4){
				cout<<"IMPOSSIBLE\n";
				f=1;
				break;
			}else if(kd[i].size()==2){
				int id1=kd[i][0].first,id2=kd[i][1].first;
				int way1=kd[i][0].second,way2=kd[i][1].second;
				if(way1==0)id1=opp(id1);
				if(way2==0)id2=opp(id2);
				g[opp(id1)].push_back(id2);
				g[opp(id2)].push_back(id1);		
			}else if(kd[i].size()==1){
				int id=kd[i][0].first,way=kd[i][0].second;
				if(way==0)id=opp(id);
				g[opp(id)].push_back(id);
			}else if(kd[i].size()==3){
				int id1=kd[i][0].first,id2=kd[i][1].first;
				int id3=kd[i][2].first;
				int way1=kd[i][0].second,way2=kd[i][1].second;
				int way3=kd[i][2].second;
				if(vis[id1][way1]){
					while(!kd[i].empty())kd[i].pop_back();
					kd[i].push_back({id2,way2});
					kd[i].push_back({id3,way3});
				}
				if(vis[id2][way2]){
					kd[i].pop_back();
					kd[i].pop_back();
					kd[i].push_back({id3,way3});
				}
				if(vis[id3][way3]){
					kd[i].pop_back();
				}
				i-=1;
			}
		}
		if(f)continue;
		for(int i=1;i<=2*num;i++){
			if(!dfn[i])tarjan(i);
		}
		for(int i=1;i<=num;i++){
			if(gro[i]==gro[i+num]){
				cout<<"IMPOSSIBLE\n";
				f=1;
				break;
			}
		}
		if(f)continue;
		cout<<"POSSIBLE\n";
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){
				if(b[i][j]!=0){
					int id=b[i][j];
					if(gro[id]>gro[opp(id)]){
						cout<<"-";
					}else{
						cout<<"|";
					}
				}else{
					cout<<ma[i][j];
				}
			}
			cout<<"\n";
		}
	}
	return 0;
}
```
