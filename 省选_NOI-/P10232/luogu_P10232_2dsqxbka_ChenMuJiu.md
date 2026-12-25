[Link](https://www.luogu.com.cn/problem/P10232)

## 1. Description

在一个 $n\times m$ 的棋盘上，有 $k$ 个格子是特殊格子，当移动到这些格子上的时候，会向一个指定方向转动，然后按照当前方向移动，当将要移动到棋盘外时，将到达棋盘的另一侧。

现在给定 $q$ 个询问 $(a,b,c,d)$，询问 $(a,b)$ 到达 $(c,d)$ 需要的最小转弯次数。

## 2. Solution

首先暴力可以直接对于每一个询问暴力 bfs，这个时候我们有一个重要的做法，也就是将**当前行进的方向**作为一维记入 bfs 的状态中。

这是显然的，因为当我们以一个不同的方向到达一个相同的格子，它将到达的下一个格子显然不同。

此时我们延续这一思想，将每一个关键点拆成 $4$ 个不同的点，分别对应以上下左右的方向**离开**这个点的状态，那么每一个点，显然有且只有一条出边，指向它将达到的下一个**唯一确定**的状态。

同时存在一个朴素结论，每一个点都将会有且仅有一条入边，这条入边**必定**存在。

证明十分容易，首先证明每一个点最多只有一条入边。

考虑对于一个状态 $(x,y,d)$，根据离开这个点的方向，我们可以倒推出到达这个点的方向，然后按照这个方向往回找，一定可以找到一个点，因为往回倒退一圈可以倒回自己的另一个状态，而我们找到这个位置 $(x^{\prime},y^{\prime},d^{\prime})$ 后，这个方向上的其他所有点，都会在到达 $(x,y,d)$ 之前，到达 $(x^{\prime},y^{\prime})$ 这个点的其他状态，然后偏移向其他方向。

从而，由于所有点都有出边，而每一个点最多只有一条入边，所以每一个点都有入边。

这样，我们可以得到这张图将由若干个简单环构成，因此我们可以预处理出所有环。

此时在询问时，我们可以求出 $(a,b)$ 分别向四个方向走可以到达的下一个状态，和可以到达 $(c,d)$ 所有状态，这样的状态最多分别有 $4$ 个，然后通过记录下的环计算这些状态之间的距离，也就是一个简单的环上求距离的问题，当然，要特判无需转弯即可到达的情况。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=1e6+5,M=1e5+5,inf=0x3f3f3f3f;
int n,m,k,q,tot;
int pos[M<<2],len[M<<2],bel[M<<2],x[M],y[M];
bool kind[M],vis[M<<2];
vector<pii>Row[N],Line[N];
/*
对应的点: idx+k*dir 
向下 : x+1 0
向右 : y+1 1
向上 : x-1 2
向左 : y-1 3 
*/
int find(int x,int y,int dir){
	if(dir==0){//x+1
		if(Line[y].size()==0)return -1;
		auto it=upper_bound(Line[y].begin(),Line[y].end(),pii{x+1,0});
		if(it==Line[y].end())it=Line[y].begin();
		return it->second;
	}else if(dir==1){//y+1
		if(Row[x].size()==0)return -1;
		auto it=upper_bound(Row[x].begin(),Row[x].end(),pii{y+1,0});
		if(it==Row[x].end())it=Row[x].begin();
		return it->second;
	}else if(dir==2){//x-1
		if(Line[y].size()==0)return -1;
		auto it=upper_bound(Line[y].begin(),Line[y].end(),pii{x,0});
		if(it==Line[y].begin())it=Line[y].end();
		return (--it)->second;
	}else{//y-1
		if(Row[x].size()==0)return -1;
		auto it=upper_bound(Row[x].begin(),Row[x].end(),pii{y,0});
		if(it==Row[x].begin())it=Row[x].end();
		return (--it)->second;
	}
}
int turn(int dir,int opt){
	if(opt==1){
		if(dir==0)return 3;
		return dir-1;
	}else{
		if(dir==3)return 0;
		return dir+1; 
	}
}
int cal(int s,int t){
	int poss=pos[s],post=pos[t];
	if(poss<=post)return post-poss;
	return len[bel[s]]+post-poss;
}
int search(int x,int y){
	auto it=lower_bound(Row[x].begin(),Row[x].end(),pii{y,0});
	if(it==Row[x].end())return -1;
	if(it->first==y)return it->second;
	return -1;
}
bool check1(int x,int y1,int y2){
	if(y1>y2)swap(y1,y2);
	int idx=find(x,y1,1);
	if(idx==-1)return true;
	if(y[idx]<=y1||y[idx]>=y2)return true;
	idx=find(x,y1,3);
	if(idx==-1)return true;
	if(y1<=y[idx]&&y[idx]<=y2)return true;
	return false;
}
bool check2(int y,int x1,int x2){
	if(x1>x2)swap(x1,x2);
	int idx=find(x1,y,0);
	if(idx==-1)return true;
	if(x[idx]<=x1||x[idx]>=x2)return true;
	idx=find(x1,y,2);
	if(idx==-1)return true;
	if(x1<=x[idx]&&x[idx]<=x2)return true;
	return false;
}
signed main(){
	read(n),read(m),read(k);
	char opt;
	for(int i=1;i<=k;i++){
		read(x[i]),read(y[i]);
		opt=getchar();
		while(opt!='L'&&opt!='R')opt=getchar();
		kind[i]=(opt=='R');
		Row[x[i]].push_back({y[i],i});
		Line[y[i]].push_back({x[i],i});
	}
	for(int i=1;i<=n;i++)sort(Row[i].begin(),Row[i].end());
	for(int i=1;i<=m;i++)sort(Line[i].begin(),Line[i].end());
	for(int i=1,now,dir,idx;i<=k*4;i++){
		if(vis[i])continue;
		tot++,dir=(i-1)/k,now=i-dir*k,idx=i;
		while(!vis[idx]){
			pos[idx]=(++len[tot]),vis[idx]=1,bel[idx]=tot;
			now=find(x[now],y[now],dir);
			dir=turn(dir,kind[now]);
			idx=dir*k+now;
		}
	}
	read(q);
	int tmp1[4],tmp2[4]; 
	for(int i=1,a,b,c,d,ans,idx,cnt1,cnt2,add;i<=q;i++){
		read(a),read(b),read(c),read(d);
		idx=search(a,b);
		if(a==c&&check1(a,b,d)){
			puts("0");
			continue;
		}
		if(b==d&&check2(b,a,c)){
			puts("0");
			continue;
		}
		add=0;
		if(~idx){
			cnt1=4;
			for(int dir=0;dir<4;dir++)
				tmp1[dir]=idx+dir*k;
		}else{
			add++,cnt1=0;
			for(int dir=0,to,todir;dir<4;dir++){
				to=find(a,b,dir);
				if(to==-1)continue;
				todir=turn(dir,kind[to]);
				tmp1[cnt1++]=todir*k+to;
			}
		}
		idx=search(c,d);
		if(~idx){
			add--,cnt2=4;
			for(int dir=0;dir<4;dir++)
				tmp2[dir]=idx+dir*k;	
		}else{
			cnt2=0;
			for(int dir=0,to,todir;dir<4;dir++){
				to=find(c,d,dir);
				if(to==-1)continue;
				todir=(dir>=2?dir-2:dir+2);
				tmp2[cnt2++]=todir*k+to;
			}
		}
		ans=0x3f3f3f3f;
		for(int j=0;j<cnt1;j++){
			for(int k=0;k<cnt2;k++){
				if(bel[tmp1[j]]!=bel[tmp2[k]])continue;
				tomin(ans,cal(tmp1[j],tmp2[k])+add);
			}
		}
		if(ans==inf)puts("-1");
		else write(ans),Nxt;
	}
}
```
