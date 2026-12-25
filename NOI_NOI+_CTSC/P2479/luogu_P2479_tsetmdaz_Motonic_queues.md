## 题目大意
给定 $N$ 个二维点，找到一个点，最小化其在平面内最大曼哈顿距离与最小曼哈顿距离的差，并输出。

## 思路分析
注意到维护平面内二维点的关系，考虑使用 2-D Tree。

思考一下如何统计答案，只要把求最近最远点对（[P6247](https://www.luogu.com.cn/problem/P6247)）统计答案的部分根据曼哈顿距离的定义改改就有了。

## Talk is cheap,show me the code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=2e5+5,Dim=2;
int n,rt,Spl;
int ans[N][2];
struct P{
	int pos[Dim];
}po[N];
struct node{
	int l,r,d;
	int mi[Dim],ma[Dim];
}kd[N<<4];

int dis(int a,int b){
	int res=0;
	for(int w=0;w<Dim;w++)res+=abs(po[a].pos[w]-po[b].pos[w]);
	return res;
}
bool cmp(P a,P b){return a.pos[Spl]<b.pos[Spl];}

void update(int x){
	for(int w=0;w<Dim;w++)kd[x].mi[w]=kd[x].ma[w]=po[x].pos[w];
	if(kd[x].l){
		int tmp=kd[x].l;
		for(int w=0;w<Dim;w++){
			kd[x].mi[w]=min(kd[x].mi[w],kd[tmp].mi[w]);
			kd[x].ma[w]=max(kd[x].ma[w],kd[tmp].ma[w]);
		}
	}
	if(kd[x].r){
		int tmp=kd[x].r;
		for(int w=0;w<Dim;w++){
			kd[x].mi[w]=min(kd[x].mi[w],kd[tmp].mi[w]);
			kd[x].ma[w]=max(kd[x].ma[w],kd[tmp].ma[w]);
		}
	}
}
int build(int l,int r,int wd){
	if(l>r)return 0;
	if(l==r){
		update(l);return l;
	}
	int mid=l+r>>1;
	node &x=kd[mid];Spl=wd;
	x.d=wd,nth_element(po+l,po+mid,po+r+1,cmp);
	x.l=build(l,mid-1,wd^1),x.r=build(mid+1,r,wd^1);
	update(mid);
	return mid;
}
int fi(int a,int b){
	int res=0;
	for(int w=0;w<Dim;w++){
		if(kd[b].mi[w]>po[a].pos[w])res+=abs(kd[b].mi[w]-po[a].pos[w]);
		if(kd[b].ma[w]<po[a].pos[w])res+=abs(kd[b].ma[w]-po[a].pos[w]);
	}
	return res;
}
int fa(int a,int b){
	int res=0;
	for(int w=0;w<Dim;w++){
		res+=max(abs(po[a].pos[w]-kd[b].mi[w]),abs(po[a].pos[w]-kd[b].ma[w]));
	}
	return res;
}
void qryi(int x,int y){
	if(y!=x)ans[y][0]=min(ans[y][0],dis(x,y));
	if(!(kd[x].l+kd[x].r))return;
	int disl=kd[x].l?fi(y,kd[x].l):1e18,disr=kd[x].r?fi(y,kd[x].r):1e18;
	if(disl<disr){
		if(disl<ans[y][0])qryi(kd[x].l,y);
		if(disr<ans[y][0])qryi(kd[x].r,y);
	}else{
		if(disr<ans[y][0])qryi(kd[x].r,y);
		if(disl<ans[y][0])qryi(kd[x].l,y);
	}
}

void qrya(int x,int y){
	if(y!=x)ans[y][1]=max(ans[y][1],dis(x,y));
	if(!(kd[x].l+kd[x].r))return;
	int disl=kd[x].l?fa(y,kd[x].l):-1e18,disr=kd[x].r?fa(y,kd[x].r):-1e18;
	if(disl>disr){
		if(disl>ans[y][1])qrya(kd[x].l,y);
		if(disr>ans[y][1])qrya(kd[x].r,y);
	}else{
		if(disr>ans[y][1])qrya(kd[x].r,y);
		if(disl>ans[y][1])qrya(kd[x].l,y);
	}
}

signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		double u,v;
		cin>>u>>v;
		po[i]=P{u,v};
		ans[i][0]=1e18;
		ans[i][1]=-1e18;
	}
	rt=build(1,n,0);
	for(int i=1;i<=n;i++){
		qryi(rt,i);
		qrya(rt,i);
	}
	int lans=1e18;
	for(int i=1;i<=n;i++){
		lans=min(lans,-ans[i][0]+ans[i][1]);
	}
	cout<<lans;
	return 0;
}
```
