# 前言
很有意思的一道大模拟。

~~WA 了 27 发后终于过了。~~

## 前置知识/能力
- 2-SAT
- 极强的码力

# 正文

## 解法 0（暴力 DFS）

实际上只需枚举每个炮台建成 A 型与 B 型的所有情况即可。设有 $pt$ 个炮台，则时间复杂度为 $O(2^{pt})$。

## 正解

### 2-SAT 的构造

在想解法 0 时，我们发现，每一个炮台只有 $2$ 个情况： A  型炮台与 B 型炮台。

两种情况？

这不就对应 2-SAT 的 0 与 1 吗？

那 2-SAT 的约束条件呢？

我们看到题目中的一句话：他想让每一处空地都会被至少一束激光打到。

什么意思？

首先，每一块空地至多会被激光从上下以及左右两束激光击中。否则，则必有一束或多束激光穿过障碍或击中炮塔（可以自己构造激光模拟）。

所以，对于每一块空地，都有以下三种情况（设第 $i$ 个炮台的状态为 $a_i$）：

1. 该空地可以被炮台 $x,y$ 发射的激光束穿过。设此时炮台 $x$ 的状态为 $p$，炮台 $y$ 的状态为 $q$，则约束条件就是 $a_x=p\ \operatorname{or}\ a_y=q$。

2. 该空地仅可以被炮台 $x$ 发射的激光束穿过。设此时炮台 $x$ 的状态为 $p$。因为每一处空地都会被至少一束激光打到，所以炮台 $x$ 的状态必为 $p$，故约束条件为 $a_x=p\ \operatorname{or}\ a_x=p$。

3. 该空地所有炮台都无法打到。此时无论如何都无法满足题目要求，所以无解，直接输出 `IMPOSSIBLE`。

### 激光束的模拟

细节较多，调代码时要耐心。

这里 dfs 返回的是激光是否击中炮台。

```cpp
int dx[5]={0,-1,1,0},dy[5]={1,0,0,-1};
bool dfs(int x,int y,int d){
	if(ch[x][y]=='-'||ch[x][y]=='|')return 0;
	if(x==0||y==0||x>n||y>m)return 1;
	if(ch[x][y]=='.')return dfs(x+dx[d],y+dy[d],d);
	if(ch[x][y]=='\\'){
		if(d==0)d=2;
		else if(d==1)d=3;
		else if(d==2)d=0;
		else if(d==3)d=1;
		return dfs(x+dx[d],y+dy[d],d);
	}
	if(ch[x][y]=='/'){
		if(d==0)d=1;
		else if(d==1)d=0;
		else if(d==2)d=3;
		else if(d==3)d=2;
		return dfs(x+dx[d],y+dy[d],d);
	}
	if(ch[x][y]=='#')return 1;
}
```

对于每一个炮台，判断其是否可以设为 A 型或 B 型（不会击中其他炮台）。若可以，则对该方向激光所穿过的所有空地进行标记（用来构造 2-SAT）。若该炮台既不可以被设为 A 型，也不可以被设为 B 型，则证明无解，直接输出 `IMPOSSIBLE`（这里的 dfs1 函数是用来标记空地的）。

```cpp
int flag=0,flag2=0;
if(dfs(i+dx[0],j+dy[0],0)&&dfs(i+dx[3],j+dy[3],3)){
	dfs1(i+dx[0],j+dy[0],0,i,j,0);dfs1(i+dx[3],j+dy[3],3,i,j,0);flag++;
}
if(dfs(i+dx[1],j+dy[1],1)&&dfs(i+dx[2],j+dy[2],2)){
	dfs1(i+dx[1],j+dy[1],1,i,j,1);dfs1(i+dx[2],j+dy[2],2,i,j,1);flag2++;
}
dirx[cnt]=flag*2+flag2;
if(flag*2+flag2==0){
	puts("IMPOSSIBLE");
	return 0;
}
```

然后直接套 2-SAT 模板就可以了。

### 代码

码风奇丑，勿喷。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
char ch[55][55];int n,m,cnt,dx[5]={0,-1,1,0},dy[5]={1,0,0,-1};
int pt[55][55][2][5],ptn[55][55],ptx[25055],pty[25055];
vector<int> ed[20005]; 
int q[20005],cntb,to,inq[20005],dfn[20005],minm[20005],col[20005],tim,dirx[20005];
bool dfs(int x,int y,int d){
	if(ch[x][y]=='-'||ch[x][y]=='|')return 0;
	if(x==0||y==0||x>n||y>m)return 1;
	if(ch[x][y]=='.')return dfs(x+dx[d],y+dy[d],d);
	if(ch[x][y]=='\\'){
		if(d==0)d=2;
		else if(d==1)d=3;
		else if(d==2)d=0;
		else if(d==3)d=1;
		return dfs(x+dx[d],y+dy[d],d);
	}
	if(ch[x][y]=='/'){
		if(d==0)d=1;
		else if(d==1)d=0;
		else if(d==2)d=3;
		else if(d==3)d=2;
		return dfs(x+dx[d],y+dy[d],d);
	}
	if(ch[x][y]=='#')return 1;
}
void dfs1(int x,int y,int d,int col1,int col2,int col3){
	if(x==0||y==0||x>n||y>m||ch[x][y]=='#')return ;
	if(d==0||d==3)pt[x][y][0][0]=col1,pt[x][y][0][1]=col2,pt[x][y][0][2]=col3;
	else pt[x][y][1][0]=col1,pt[x][y][1][1]=col2,pt[x][y][1][2]=col3;
	if(ch[x][y]=='.')dfs1(x+dx[d],y+dy[d],d,col1,col2,col3);
	if(ch[x][y]=='\\'){
		if(d==0)d=2;
		else if(d==1)d=3;
		else if(d==2)d=0;
		else if(d==3)d=1;
		dfs1(x+dx[d],y+dy[d],d,col1,col2,col3);
	}
	if(ch[x][y]=='/'){
		if(d==0)d=1;
		else if(d==1)d=0;
		else if(d==2)d=3;
		else if(d==3)d=2;
		dfs1(x+dx[d],y+dy[d],d,col1,col2,col3);
	}
}
void tar(int x){
	q[to++]=x;inq[x]=1;
	dfn[x]=++tim;
	minm[x]=dfn[x];
	for(int i=0;i<ed[x].size();i++){
		int nx=ed[x][i];
		if(dfn[nx]){
			if(inq[nx]){
				minm[x]=min(minm[x],dfn[nx]);
			}
		}
		else{
			tar(nx);
			minm[x]=min(minm[x],minm[nx]);
		} 
	}
	if(dfn[x]==minm[x]){
		cntb++;
		int nx=0;
		do{
			nx=q[--to];
			col[nx]=cntb;
			inq[nx]=0;
		}while(minm[nx]!=dfn[nx]&&to);
	}
}
void add(int u,int x,int v,int y){
		if(x==0&&y==0){
			ed[u+cnt].push_back(v);
			ed[v+cnt].push_back(u);
		}
		if(x==1&&y==0){
			ed[u].push_back(v);
			ed[v+cnt].push_back(u+cnt);
		}
		if(x==0&&y==1){
			ed[u+cnt].push_back(v+cnt);
			ed[v].push_back(u);
		}
		if(x==1&&y==1){
			ed[u].push_back(v+cnt);
			ed[v].push_back(u+cnt);
		}
}
signed main()
{
	int T;cin>>T;
	while(T--){
		for(int i=0;i<=2*cnt;i++)ed[i].clear();
		memset(pt,0,sizeof(pt));
		memset(ch,0,sizeof(ch));
		memset(ptn,0,sizeof(ptn));
		memset(ptx,0,sizeof(ptx));
		memset(pty,0,sizeof(pty));
		memset(q,0,sizeof(q));
		memset(inq,0,sizeof(inq));
		memset(dfn,0,sizeof(dfn));
		memset(minm,0,sizeof(minm));
		memset(col,0,sizeof(col));
		memset(col,0,sizeof(dirx));cnt=0;
		cntb=0,to=0,tim=0;
		
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			scanf("%s",ch[i]+1);
		}
		int xx=0;
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++) {
			if(ch[i][j]=='-'||ch[i][j]=='|'){
				ptn[i][j]=++cnt;ptx[cnt]=i;pty[cnt]=j;
				int flag=0,flag2=0;
				if(dfs(i+dx[0],j+dy[0],0)&&dfs(i+dx[3],j+dy[3],3)){
					dfs1(i+dx[0],j+dy[0],0,i,j,0);dfs1(i+dx[3],j+dy[3],3,i,j,0);flag++;
				}
				if(dfs(i+dx[1],j+dy[1],1)&&dfs(i+dx[2],j+dy[2],2)){
					dfs1(i+dx[1],j+dy[1],1,i,j,1);dfs1(i+dx[2],j+dy[2],2,i,j,1);flag2++;
				}
				dirx[cnt]=flag*2+flag2;
				if(flag*2+flag2==0)xx=1;
			}
		}
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++) {
			if(ch[i][j]=='.')
			if(!pt[i][j][0][0]&&!pt[i][j][1][0])xx=1;
			
		}
		if(xx){
			puts("IMPOSSIBLE");continue;
		}
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			if(ch[i][j]=='.'){
				int x=ptn[pt[i][j][0][0]][pt[i][j][0][1]],x2=pt[i][j][0][2];
				int y=ptn[pt[i][j][1][0]][pt[i][j][1][1]],y2=pt[i][j][1][2];
				if(pt[i][j][0][0]&&pt[i][j][1][0]){
					add(x,x2,y,y2);
				}
				else if(pt[i][j][0][0]){
					add(x,x2,x,x2);
				}
				else{
					add(y,y2,y,y2);
				}
			}
		}
		for(int i=1;i<=cnt;i++){
			if(dirx[i]==1)add(i,1,i,1);
			else if(dirx[i]==2)add(i,0,i,0);
		}
		for(int i=1;i<=2*cnt;i++)
		if(!dfn[i]){to=0;
		tar(i);
		}
		for(int i=1;i<=cnt;i++)
		if(col[i]==col[i+cnt]){
			xx=1;
		}
		if(xx){
			puts("IMPOSSIBLE");continue;
		}
		puts("POSSIBLE");
		for(int i=1;i<=cnt;i++)
		if(col[i]>col[i+cnt]){
			ch[ptx[i]][pty[i]]='|';			
		}
		else{
			ch[ptx[i]][pty[i]]='-';
		}
		for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++)
		putchar(ch[i][j]);puts("");
		}
		
		
	}   
	 return 0;
}



```
