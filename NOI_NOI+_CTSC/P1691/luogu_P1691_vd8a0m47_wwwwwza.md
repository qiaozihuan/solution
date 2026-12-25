假设已经找到了一条最优的直线，将其平移直到不能再次移动，发现这条直线上一定存在至少一个端点。

枚举每一个端点，求出这个端点和其他端点所在直线的斜率（这两个端点的 $y$ 不能相等，不然斜率为 $0$ 不满足题目要求）。

将斜率从小到大排序，然后用类似扫描线的思路扫一遍，第一次遇到一条线段（即遇到这条线段的一个端点）时，将其价值加入，否则将价值减去。

注意，若许多点的斜率相等时，要先处理能加入价值的点。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5;
const double eps=1e-5;
int n,ans=0;
bool vis[N];
struct node{
	int l,r,x;
}line[N];
struct dot{
	double k;
	int pos;
}a[N];
double calc(int x1,int y1,int x2,int y2){
	return (double)(x1-x2)/(y1-y2);
}
bool cmp(dot p,dot q){
	return p.k<q.k;
}
void solve(int x,int y,int val){
	int tot=0,res=val;
	ans=max(ans,val);
	for(int i=1;i<=n;i++){
		if(line[i].x==y)continue;
		a[++tot]={calc(line[i].l,line[i].x,x,y),i};
		a[++tot]={calc(line[i].r,line[i].x,x,y),i};
		vis[i]=0;
	}
	sort(a+1,a+1+tot,cmp);
//	for(int i=1;i<=tot;i++)cout <<a[i].k<<" "<<a[i].pos<<endl;
	for(int i=1,j=1;i<=tot;i=j+1){
		j=i;
		while(a[j].k==a[i].k&&j<=tot)j++;
		j--;
		int p=res;
		for(int k=i;k<=j;k++){
			if(!vis[a[k].pos]){
				res+=line[a[k].pos].r-line[a[k].pos].l;
			}
		}
		ans=max(ans,res);
		res=p;
		for(int k=i;k<=j;k++){
			if(!vis[a[k].pos]){
				vis[a[k].pos]=1;
				res+=line[a[k].pos].r-line[a[k].pos].l;
			}else{
				vis[a[k].pos]=0;
				res-=line[a[k].pos].r-line[a[k].pos].l;
			}
		}
	}
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d%d%d",&line[i].l,&line[i].r,&line[i].x);
		if(line[i].l>line[i].r)swap(line[i].l,line[i].r);
	}
	for(int i=1;i<=n;i++){
		solve(line[i].l,line[i].x,line[i].r-line[i].l);
		solve(line[i].r,line[i].x,line[i].r-line[i].l);
	}
	printf("%d",ans);
	return 0;
}
```
