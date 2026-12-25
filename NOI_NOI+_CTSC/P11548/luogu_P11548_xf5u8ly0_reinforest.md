没有什么算法难度，但是不好想，评绿或蓝皆可。

思路：用 $O(n^2)$ 的时间复杂度枚举矩形的其中两个顶点，作为矩形的对角线，新开一个数组存这些对角线。

然后按照对角线长度排序（对角线长度相同，按照对角线中点的横坐标排序，如果还相同按照中点纵坐标排序）。

排序过后，找到每一个中点相同且对角线长度相同的对角线的集合，在每一个集合里再枚举两条对角线，就可以组成一个矩形（对角线互相平分，且对角线相等的四边形是矩形）。

对于每一个矩形，计算面积并更新最大值。

`long long` 会炸，注意需要开 `__int128` 或者高精度，并且需要手写平方根算法。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int n,mcnt;
struct point{
	int x,y;
}arr[1505];
struct edge{
	point md,a,b;
	ll len;
}sz[1505*1505];
ll ans;
ll scnt;
ll sqdis(point a,point b){
	ll xa=a.x,ya=a.y,xb=b.x,yb=b.y; 
	return (xa-xb)*(xa-xb)+(ya-yb)*(ya-yb);
}
bool cmp(edge a,edge b){
	if(a.len==b.len){
		if(a.md.x==b.md.x)return a.md.y<b.md.y;
		else return a.md.x<b.md.x;
	}else return a.len>b.len;
}
ll mySqrt(ll x){
	if(x<=0)return 0;
	ll begin=1,end=8000000000000000000ll,ret;
	ll miid;
	while(begin<=end){
		miid=begin+(end-begin)/2;
		if(miid*miid<x){
			begin=miid+1;
		}else{
			end=miid-1;
			ret=miid;
		}
	}
	return ret;
}
void print(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)	print(x/10);
	putchar(x%10+'0');
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d%d",&arr[i].x,&arr[i].y);
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			sz[++scnt]={
			{arr[i].x+arr[j].x,arr[i].y+arr[j].y},
			{arr[i].x,arr[i].y},
			{arr[j].x,arr[j].y},sqdis(arr[i],arr[j])};
		}
	}
	sort(sz+1,sz+scnt+1,cmp);
	for(int i=1;i<=scnt;i++){
		int j=i+1;
		while(sz[i].md.x==sz[j].md.x && sz[i].md.y==sz[j].md.y && sz[j].len==sz[i].len){
			j++;
		}
		for(int k=i;k<j;k++){
			for(int l=k+1;l<j;l++){
				ans=max(ans,sqdis(sz[k].a,sz[l].a)*sqdis(sz[k].a,sz[l].b));
			}
		}
		i=j-1;
	}
	print(mySqrt(ans));
	return 0;
}
```
