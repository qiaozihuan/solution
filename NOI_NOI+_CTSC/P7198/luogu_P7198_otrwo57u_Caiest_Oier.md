# [P7198](https://www.luogu.com.cn/problem/P7198)    
太菜了模拟赛被这题吊锤。    

因为天兵随便走所以暂且不考虑。     

首先点出一点很容易被读错的点：      
#### 每发动一次超能力，这次超能力可以进行任意多次交换！    
于是我们不妨先让双方士兵都走到不能走了为止，然后交换所有骑兵步兵，再让他们继续走。      

首先有一个思路就是二分答案，于是转化成判定一个 $mid$ 是否合法。    

考虑先对于每个骑兵步兵，钦定他们的终点，令 $dis_{i,j}$ 表示兵 $i$ 走到 $j$ 目标点，需切换模式的最小次数，这个可以 bfs 求出。这时候我们发现，钦定终点后，全体士兵所需要的最小超能力次数就是 $\max dis_{i,dst_i}$，这里 $dst_i$ 指兵 $i$ 的目标点。    

但是我们还有天兵。天兵的作用就是先把天兵走到某个位置，然后用超能力换一个士兵过去。所以我们并不需要将所有的士兵都用上一段的方式走过去，也就是说我们可以减少 $\max dis_{i,dst_i}$。同时我们发现，使用天兵和上一段的方式是不冲突的，所以天兵的使用次数可以取到 $mid$，而对于剩下的普通兵，如果 $dis_{i,j}\le mid$，则兵 $i$ 可以匹配到 $j$ 目标点。于是我们将目标点拆一下点，连个边，跑一个二分图最大匹配，令匹配大小为 $cnt$，则如果剩下的 $n-cnt$ 个点可以用天兵弄走，答案就合法。于是合法的判定条件就变成 $cnt+mid\ge2\times k$，问题就解决了。     

代码：  

```cpp
#include<bits/stdc++.h>
using namespace std;
int h,w,k,t;
int x[1003],y[1003],ht[1003][1003],dis[1003][1003],k1,k2,k3,k4,k5,k6,k7,k8,k9;
int v[1003][1003][2];
int x2[1003],y2[1003],r[1003],fx[6][2]={{-1,0},{0,1},{1,0},{0,-1}};
struct pr{
	int X;
	int Y;
	int zt;
}bl1,bl2,bl3;
int lft,rgt,mid;
deque<pr>q;
struct Edge{
	int ed;
	int nxt;
	int v;
}E[500003];
int totE,head[500003];
void addEdge(int st,int ed,int v){
	E[++totE].ed=ed;
	E[totE].v=v;
	E[totE].nxt=head[st];
	head[st]=totE;
	return;
}
int ret;
int cs[500003];
queue<int>Q2;
bool bfs(){
	for(int i=1;i<=2*k+r[t]+20;i++)cs[i]=-1;
	cs[2*k+r[t]+1]=1;
	Q2.push(2*k+r[t]+1);
	while(!Q2.empty()){
		k1=Q2.front();
		Q2.pop();
		for(int i=head[k1];i;i=E[i].nxt){
			if(E[i].v<=0)continue;
			if(cs[E[i].ed]!=-1)continue;
			cs[E[i].ed]=cs[k1]+1;
			Q2.push(E[i].ed);
		}
	}
	return (cs[2*k+r[t]+2]!=-1);
}
int dfs(int now,int fl){
	if(now==2*k+r[t]+2)return fl;
	int rem=fl,uu;
	for(int i=head[now];i;i=E[i].nxt){
		if(E[i].v<=0)continue;
		if(cs[E[i].ed]!=cs[now]+1)continue;
		uu=dfs(E[i].ed,min(rem,E[i].v));
		E[i].v-=uu;
		E[i^1].v+=uu;
		rem-=uu;
	} 
	return fl-rem;
}
bool chk(int X){
	int yyuyu=0;
	for(int i=1;i<=2*k+r[t]+20;i++)head[i]=0;
	totE=1;
	for(int i=1;i<=2*k;i++){
		for(int j=1;j<=t;j++){
			if(dis[i][j]>X)continue;
			for(int u=r[j-1]+1;u<=r[j];u++){
				addEdge(i,2*k+u,1);
				addEdge(2*k+u,i,0);
			}
		}
	}
	for(int i=1;i<=2*k;i++){
		addEdge(2*k+r[t]+1,i,1);
		addEdge(i,2*k+r[t]+1,0);
	}
	for(int i=2*k+1;i<=2*k+r[t];i++){
		addEdge(i,2*k+r[t]+2,1);
		addEdge(2*k+r[t]+2,i,0);
	}
	ret=0;
	while(bfs())yyuyu+=dfs(2*k+r[t]+1,214748364);
	return (yyuyu+X>=2*k);
}
int main(){
	scanf("%d%d%d%d",&h,&w,&k,&t);
	for(int i=1;i<=k*2+1;i++)scanf("%d%d",&x[i],&y[i]);
	for(int i=1;i<=t;i++)scanf("%d%d%d",&x2[i],&y2[i],&r[i]);
	for(int i=1;i<=h;i++){
		for(int j=1;j<=w;j++)scanf("%d",&ht[i][j]);
	}
	for(int i=2;i<=t;i++)r[i]+=r[i-1];
	for(int i=1;i<=k*2;i++){
		for(int j=1;j<=h;j++){
			for(int u=1;u<=w;u++)v[j][u][0]=v[j][u][1]=-1;
		}
		v[x[i]][y[i]][(i>k)]=0;
		bl1.X=x[i];
		bl1.Y=y[i];
		bl1.zt=(i>k);
		q.push_back(bl1);
		while(!q.empty()){
			bl1=q.front();
			q.pop_front();
			k1=bl1.X;
			k2=bl1.Y;
			for(int j=0;j<4;j++){
				if(k1+fx[j][0]<1||k1+fx[j][0]>h||k2+fx[j][1]<1||k2+fx[j][1]>w)continue;
				if(bl1.zt==0){
					if(ht[k1+fx[j][0]][k2+fx[j][1]]>=ht[k1][k2]){
						if(v[k1+fx[j][0]][k2+fx[j][1]][0]==-1||v[k1+fx[j][0]][k2+fx[j][1]][0]>v[k1][k2][0]){
							v[k1+fx[j][0]][k2+fx[j][1]][0]=v[k1][k2][0];
							bl2.X=k1+fx[j][0];
							bl2.Y=k2+fx[j][1];
							bl2.zt=0;
							q.push_front(bl2);
						}
					}
					else{
						if(v[k1+fx[j][0]][k2+fx[j][1]][1]==-1||v[k1+fx[j][0]][k2+fx[j][1]][1]>v[k1][k2][0]+1){
							v[k1+fx[j][0]][k2+fx[j][1]][1]=v[k1][k2][0]+1;
							bl2.X=k1+fx[j][0];
							bl2.Y=k2+fx[j][1];
							bl2.zt=1;
							q.push_back(bl2);
						}
					}
				}
				else{
					if(ht[k1+fx[j][0]][k2+fx[j][1]]<=ht[k1][k2]){
						if(v[k1+fx[j][0]][k2+fx[j][1]][1]==-1||v[k1+fx[j][0]][k2+fx[j][1]][1]>v[k1][k2][1]){
							v[k1+fx[j][0]][k2+fx[j][1]][1]=v[k1][k2][1];
							bl2.X=k1+fx[j][0];
							bl2.Y=k2+fx[j][1];
							bl2.zt=1;
							q.push_front(bl2);
						}
					}
					else{
						if(v[k1+fx[j][0]][k2+fx[j][1]][0]==-1||v[k1+fx[j][0]][k2+fx[j][1]][0]>v[k1][k2][1]+1){
							v[k1+fx[j][0]][k2+fx[j][1]][0]=v[k1][k2][1]+1;
							bl2.X=k1+fx[j][0];
							bl2.Y=k2+fx[j][1];
							bl2.zt=0;
							q.push_front(bl2);
						}
					}
				}
			}
		}
		for(int j=1;j<=t;j++){
			if(v[x2[j]][y2[j]][0]==-1)v[x2[j]][y2[j]][0]=214748364;
			if(v[x2[j]][y2[j]][1]==-1)v[x2[j]][y2[j]][1]=214748364;
			dis[i][j]=min(v[x2[j]][y2[j]][0],v[x2[j]][y2[j]][1]);
		}
	}
	lft=0;
	rgt=2*k+1;
	while(lft<rgt){
		mid=((lft+rgt)>>1);
		if(chk(mid))rgt=mid;
		else lft=mid+1;
	}
	printf("%d",lft);
	return 0;
} 
```
