# [P9340](https://www.luogu.com.cn/problem/P9340)      

题目相当于询问区间内的点构成的虚树大小，以 $1$ 为根建树，则答案为 $\sum_{u}v_u-(dep_{root}-1)$，对于一个点 $u$，$v_u=1$ 当且仅当其子树内存在一个点被选中。     

这个式子后半部分是好算的，对于区间 dfs 序最大和最小的点取 lca 即可得到根，于是考虑前半部分。     

对于一个固定的 $l$，$v_u=1$ 当且仅当 $r\ge mn_u$，这里的 $mn_u$ 是一个未知的，与 $l$ 相关的一个阈值。我们发现，对于每个点，它的贡献相当于一个 $\ge mn_u$ 的后缀加。于是我们更新 $mn_u$ 的时候可以使用树状数组维护。       

至于 $mn_u$ 应该怎么维护，可以考虑从后往前扫描 $l$，每新加入一个 $a_l$，则根节点到 $a_l$ 上的所有点的 $mn$ 均会变成 $l$，于是问题变成了一个链染色问题，我们用树剖将其放到区间上，就变成了 $O(n\log n)$ 次区间染色，使用 set 维护一下连续段即可，染色的时候如果颜色发生改变就 BIT 修改，复杂度 $O(n\log^2n)$。   

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,q,k1,k2,k3,k4,k5,k6,k7,k8,k9,dep[100003],F[100003][23],dfn[100003],k[100003],ndf[100003],dfnmk;
int STmn[23][100003],STmx[23][100003];
int sz[100003],mxson[100003],idx,mk[100003],tp[100003],num[100003],wz[100003];
vector<int>chn[100003];
int ans[100003],lg[100003],fsp[100003];
vector<pair<int,int> >lst[100003];
vector<int>E[100003];
int TreeAr[100003];
int QueryMin(int l,int r){return min(STmn[lg[r-l+1]][l],STmn[lg[r-l+1]][r-fsp[lg[r-l+1]]+1]);}
int QueryMax(int l,int r){return max(STmx[lg[r-l+1]][l],STmx[lg[r-l+1]][r-fsp[lg[r-l+1]]+1]);}
void dfs(int now,int p){
	dfn[now]=++dfnmk;
	ndf[dfnmk]=now;
	for(int i=1;;i++){
		if(F[F[now][i-1]][i-1]==0)break;
		F[now][i]=F[F[now][i-1]][i-1];
	}
	sz[now]=1;
	for(auto i:E[now]){
		if(i==p)continue;
		dep[i]=dep[now]+1;
		F[i][0]=now;
		dfs(i,now);
		if(sz[i]>sz[mxson[now]])mxson[now]=i;
		sz[now]+=sz[i];
	}
	return;
}
void dfs2(int now,int p,int col){
	if(!now)return;
	mk[now]=col;
	chn[col].emplace_back(now);
	dfs2(mxson[now],now,col);
	for(auto i:E[now]){
		if(i==p||i==mxson[now])continue;
		idx++;
		tp[idx]=i;
		dfs2(i,now,idx);
	}
	return;
}
int _lca(int X,int Y){
	if(dep[X]<dep[Y])swap(X,Y);
	int c=20;
	while(c--)if(dep[F[X][c]]>=dep[Y])X=F[X][c];
	c=20;
	while(c--)if(F[X][c]!=F[Y][c])X=F[X][c],Y=F[Y][c];
	if(X!=Y)return F[X][0];
	return X;
}
int lowbit(int X){return (X&(-X));}
void modify(int wz,int v){for(int i=wz;i<=m+1;i+=lowbit(i))TreeAr[i]+=v;return;}
int Query(int wz){int ret=0;for(int i=wz;i;i-=lowbit(i))ret+=TreeAr[i];return ret;}
struct Seg{
	int l;
	int r;
	int col;
}instzz;
set<Seg>R;
bool operator<(Seg X,Seg Y){
	if(X.l!=Y.l)return X.l<Y.l;
	return X.r<Y.r;
}
Seg mkpr(int l,int r,int col){
	instzz.l=l;
	instzz.r=r;
	instzz.col=col;
	return instzz;
}
int stk[100003][3],tot;
void ODTModify(int l,int r,int v){
	auto p1=R.lower_bound(mkpr(l,-1,-1));
	if(p1==R.end()||(*p1).l>l)p1--;
	int lft=-1,lc,rgt=-1,rc;
	tot=0;
	while(p1!=R.end()&&(*p1).l<=r){
		if((*p1).l<l){
			lft=(*p1).l;
			lc=(*p1).col;
		}
		if((*p1).r>r){
			rgt=(*p1).r;
			rc=(*p1).col;
		}
		stk[++tot][0]=(*p1).l;
		stk[tot][1]=(*p1).r;
		stk[tot][2]=(*p1).col;
		p1++;
	}
	for(int i=1;i<=tot;i++){
		R.erase(mkpr(stk[i][0],stk[i][1],stk[i][2]));
		modify(stk[i][2],-(stk[i][1]-stk[i][0]+1));
	}
	if(lft!=-1){
		R.insert(mkpr(lft,l-1,lc));
		modify(lc,(l-1)-lft+1);
	}
	if(rgt!=-1){
		R.insert(mkpr(r+1,rgt,rc));
		modify(rc,rgt-(r+1)+1);
	}
	R.insert(mkpr(l,r,v));
	modify(v,r-l+1);
	return;
}
void ChnModify(int now,int v){
	ODTModify(wz[tp[mk[now]]],wz[now],v);
	if(tp[mk[now]]!=1)ChnModify(F[tp[mk[now]]][0],v);
	return;
}
int main(){
	ios::sync_with_stdio(false);
	for(int i=2;i<=100000;i++)lg[i]=lg[i>>1]+1;
	for(int i=0;i<=30;i++)fsp[i]=(1<<i);
	cin>>n>>m>>q;
	for(int i=1;i<n;i++){
		cin>>k1>>k2;
		E[k1].emplace_back(k2);
		E[k2].emplace_back(k1);
	}
	dep[1]=1;
	dfs(1,0);
	tp[idx=1]=1;
	dfs2(1,0,1); 
	for(int i=1,j=0;i<=idx;i++){
		for(auto u:chn[i]){
			j++;
			num[j]=u;
			wz[u]=j;
		}
	}
	for(int i=1;i<=m;i++)cin>>k[i];
	for(int i=1;i<=m;i++)STmn[0][i]=STmx[0][i]=dfn[k[i]];
	for(int i=1;fsp[i]<=m;i++){
		for(int j=1;j+fsp[i]-1<=m;j++){
			STmn[i][j]=min(STmn[i-1][j],STmn[i-1][j+fsp[i-1]]);
			STmx[i][j]=max(STmx[i-1][j],STmx[i-1][j+fsp[i-1]]);
		}
	}
	for(int i=1;i<=q;i++){
		cin>>k1>>k2;
		ans[i]=-(dep[_lca(ndf[QueryMin(k1,k2)],ndf[QueryMax(k1,k2)])]-1);
		lst[k1].emplace_back(make_pair(i,k2));
	}
	modify(m+1,n);
	R.insert(mkpr(1,n,m+1));
	for(int i=m;i;i--){
		ChnModify(k[i],i);
		for(auto j:lst[i])ans[j.first]+=Query(j.second);
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<endl;
	return 0;
}
```
