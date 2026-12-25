昨天讲课的时候布置了这个题，就来写一下吧。

调了一个晚上+一个早上。

# 思路

首先我们要知道一个性质：每个空地在每个方向至多被一个炮台攻击到。

为什么呢？假如有两个炮台在同一方向攻击到了某一个空地，那么这两个炮台必定会互相攻击（即光路可逆）。若两个方向上都有至少两个炮台，则输出 `IMPOSSIBLE`（因为这两个方向上的炮台如果向该方向上开炮都会攻击到另一个该方向上的炮台）

同时，因为每个空地都要被攻击到，所以这个两个方向上的炮台必须至少有一个朝该方向开炮。

其实上面两点已经暗示我们使用 2-SAT 解决问题。对上面两条性质进行建模，令 $x,y$ 为两台炮台的编号，$st1,st2$ 为方向的话，有：

1. $x=\neg st1,y=\neg st2$（性质 1）
2. $x=st1$ 或 $y=st2$（性质 2）

考虑还有没有什么条件。注意到两个炮台不能够互相攻击，于是我们在炮台的两个方向也模拟光路进行寻找，如果该方向有炮台，则强制令该炮台为另一方向即可。

即：$x=\neg st$

接下来直接套用 2-SAT 板子即可。

关于输出方案：可以证明，我们选择缩完点后拓扑序大的那个点总是正确的。

# code

```cpp
#include<bits/stdc++.h>
#define fi first
#define sc second
#define pii pair<int,int>
#define pb push_back
using namespace std;
const int maxn=50+10,maxd=5000+10;
char c[maxn][maxn];
int n,m,tp[maxd],scc[maxd],dfn[maxd],low[maxd],cnt,vis[maxd],scccnt,id[maxn][maxn],idx,in[maxd];
stack<int> st;
vector<int> g[maxd],gx[maxd]; 
/*
0:|
1:-
*/
void tarjan(int u){
	dfn[u]=low[u]=++cnt;
	st.push(u);
	vis[u]=1;
	for(int v:g[u]){
		if(!dfn[v]){
			tarjan(v);
			low[u]=min(low[u],low[v]);
		}
		else if(vis[v]){
			low[u]=min(low[u],dfn[v]);
		}
	}
	if(low[u]==dfn[u]){
		int x;
		scccnt++;
		do{
			x=st.top();
			st.pop();
			scc[x]=scccnt;
			vis[x]=0;
		}while(u!=x);
	}
}
int getid(int x,int st){//x0或者x1对应的节点编号 
	return x+st*idx;
}
void link_or(int x,int st1,int y,int st2){//x=st1或者y=st2
	//若 x 取 !st1 y 必须取 st2 反之亦然
//	cout<<x<<" "<<st1<<" "<<y<<" "<<st2<<endl;
//	cout<<getid(x,!st1)<<"->"<<getid(y,st2)<<endl;
//	cout<<getid(y,!st2)<<"->"<<getid(x,st1)<<endl;
	g[getid(x,!st1)].push_back(getid(y,st2));
	g[getid(y,!st2)].push_back(getid(x,st1)); 
}
pii work(int x,int y,int dx,int dy){//初始格子为 (x,y) 方向 (dx,dy) 的激光打到的第一个炮台编号 
	//{1,0,-1,0}
	//{0,1,0,-1}
	//需要返回最后方向 
	int sx=x,sy=y;
//	cout<<"start:"<<x<<" "<<y<<endl;
	while(x>0&&y>0&&x<=n&&y<=m){
		x+=dx,y+=dy;
		if(x<=0||y<=0||x>n||y>m) break;
//		cout<<x<<" "<<y<<endl;
		if(c[x][y]=='|'||c[x][y]=='-'){
			if(dy==0) return {id[x][y],0};
			else return {id[x][y],1};
		}
		if(x==sx&&y==sy) return {0,0};
		if(c[x][y]=='/'){
			if(dx==1) dx=0,dy=-1;
			else if(dx==-1) dx=0,dy=1;
			else if(dy==1) dy=0,dx=-1;
			else dy=0,dx=1;
		}
		if(c[x][y]=='\\'){
			if(dx==1) dx=0,dy=1;
			else if(dx==-1) dx=0,dy=-1;
			else if(dy==1) dy=0,dx=1;
			else dy=0,dx=-1;
		}
		if(c[x][y]=='#') return {0,0};
	} 
	return {0,0};
}
char rev(char c){
	if(c=='|') return '-';
	return '|';
}
void debug(pii x){
	cout<<x.fi<<" "<<x.sc<<" ";
}
void clean(){
	for(int i=1;i<=idx*2;i++) g[i].clear(),gx[i].clear(),scc[i]=dfn[i]=low[i]=in[i]=tp[i]=vis[i]=0;
	cnt=idx=scccnt=0;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) c[i][j]='\0',id[i][j]=0;
	while(st.size()) st.pop();
}
void solve(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s,s=" "+s;
		for(int j=1;j<=m;j++) c[i][j]=s[j];
	} 
	for(int i=1;i<=n;i++){ 
		for(int j=1;j<=m;j++){
			if(c[i][j]=='|'||c[i][j]=='-') id[i][j]=++idx;
		}
	}
//	for(int i=1;i<=n;i++,cout<<endl) for(int j=1;j<=m;j++) cout<<id[i][j];
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(c[i][j]=='.'){
				pii d1=work(i,j,1,0),d2=work(i,j,-1,0);//上下方向
				pii d3=work(i,j,0,1),d4=work(i,j,0,-1);//左右方向
//				cout<<i<<" "<<j<<" ",debug(d1),debug(d2),debug(d3),debug(d4),cout<<endl;
				pii dx1={0,0},dx2={0,0};//最终上下/左右方向的炮台 
				if(d1.fi&&d2.fi) link_or(d1.fi,!d1.sc,d1.fi,!d1.sc),link_or(d2.fi,!d2.sc,d2.fi,!d2.sc);//|
				else dx1={d1.fi^d2.fi,d1.sc^d2.sc}; 
				if(d3.fi&&d4.fi) link_or(d3.fi,!d3.sc,d3.fi,!d3.sc),link_or(d4.fi,!d4.sc,d4.fi,!d4.sc);//-
				else dx2={d3.fi^d4.fi,d3.sc^d4.sc}; 
//				debug(dx1),debug(dx2),cout<<endl;
				if(!dx1.fi&&!dx2.fi) return cout<<"IMPOSSIBLE"<<endl,void();
				if(!dx1.fi) link_or(dx2.fi,dx2.sc,dx2.fi,dx2.sc);
				else if(!dx2.fi) link_or(dx1.fi,dx1.sc,dx1.fi,dx1.sc);
				else link_or(dx1.fi,dx1.sc,dx2.fi,dx2.sc);
			}
			else if(c[i][j]=='-'||c[i][j]=='|'){
				pii d1=work(i,j,1,0),d2=work(i,j,-1,0);//上下方向
				pii d3=work(i,j,0,1),d4=work(i,j,0,-1);//左右方向
				if((d1.fi||d2.fi)&&(d3.fi||d4.fi)) return cout<<"IMPOSSIBLE"<<endl,void();
//				cout<<i<<" "<<j<<" ",debug(d1),debug(d2),debug(d3),debug(d4),cout<<endl;
				if(d1.fi||d2.fi) link_or(id[i][j],1,id[i][j],1);//不可以摆放上下方向，否则会打到炮台 
				if(d3.fi||d4.fi) link_or(id[i][j],0,id[i][j],0);//同上； 
			} 
		} 
	}
	for(int i=1;i<=idx*2;i++) if(!dfn[i]) tarjan(i);
//	for(int i=1;i<=idx*2;i++) cout<<scc[i]<<" ";cout<<endl;
	for(int i=1;i<=idx;i++) if(scc[i]==scc[i+idx]) return cout<<"IMPOSSIBLE"<<endl,void();
	cout<<"POSSIBLE"<<endl;
	for(int i=1;i<=idx*2;i++){
		for(int j:g[i]) if(scc[i]!=scc[j]){
//			cout<<scc[i]<<"->"<<scc[j]<<endl;
			gx[scc[i]].push_back(scc[j]),in[scc[j]]++;
		}
	}
	queue<int> q;
	int tpcnt=0;
	for(int i=1;i<=scccnt;i++) if(!in[i]) tp[i]=++tpcnt,q.push(i);
	while(q.size()){
		int u=q.front();
		q.pop();
//		cout<<u<<endl;
		for(int v:gx[u]){
			in[v]--;
			if(!in[v]) q.push(v),tp[v]=++tpcnt;
		}
	}
//	for(int i=1;i<=idx*2;i++) cout<<tp[scc[i]]<<" ";cout<<endl;
	for(int i=1;i<=n;i++,cout<<endl){
		for(int j=1;j<=m;j++){
			if(c[i][j]!='|'&&c[i][j]!='-') cout<<c[i][j];
			else cout<<(tp[scc[id[i][j]]]>tp[scc[id[i][j]+idx]]?'|':'-');
		}
	}
}
int main(){
//	freopen("in.txt","r",stdin);
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    int t=1;
    cin>>t;
    while(t--) solve(),clean();
    return 0;
}
/*
Samples
input:
1
4 4
#.\|
//-.
/-.#
\#.#
output:
POSSIBLE at last testcase
THINGS TODO:
检查freopen，尤其是后缀名
检查空间
检查调试语句是否全部注释
*/
```
