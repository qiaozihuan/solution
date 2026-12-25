首先，一眼广搜，不用多讲。

用队列维护广搜，每次用吸引到的磁石去扩展，可以 $O(n^2)$（每次遍历一遍磁石集合）。

第二，整理一下每次扩展我们都需要取那些磁石。

是距离小于等于吸引半径，质量小于等于磁力的磁石。

其中吸引半径与磁力都是定值，尝试用数据结构维护。

平衡树很难维护二维的东西。

CDQ 分治感觉可以。

但是，分块当然是最好选择。

对磁石的距离排序，分块，在每块内部对质量排序。

每次扩展的时候，可以把块分为 3 类。

第一类：最大距离小于等于吸引半径的。

第二类：最大距离大于吸引半径的第一个块。

第三类：其他的块。

首先，第三类的块中，不可能出现合法的磁石（因为距离限制）。

第二类的块中（只有一个），有可能出现合法的磁石，直接暴力 $O(\sqrt{n})$ 判断来取即可。

第一类的块中，只用看质量，看质量只可能是块头的几个被取走。

但是第一类的块还是会增加时间复杂度。

对于第一类的块，我们取走之后就可以改变块端点。

处理所有第一类的块的时间复杂度是 $O(n\sqrt{n})$（每个块一次操作均摊 $O(1)$）。

于是时间复杂度 $O(n\sqrt{n})$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,x_0,y_0;
struct node{
	int d,m,p,r;
}a[250010];
queue<int>q;
bool cmp1(node x,node y){
	return x.d<y.d;
} 
bool cmp2(node x,node y){
	return x.m<y.m;
}
int l[1010],r[1010],pos[250010];
int maxd[1010];
bool vis[250010];
signed main() {
	cin>>x_0>>y_0>>a[0].p>>a[0].r>>n;
	a[0].d=0,a[0].r*=a[0].r,a[0].m=2e9;
	for(int i=1;i<=n;i++){
		int x,y;
		cin>>x>>y>>a[i].m>>a[i].p>>a[i].r;
		a[i].r*=a[i].r;
		a[i].d=(x_0-x)*(x_0-x)+(y_0-y)*(y_0-y);
	}
	sort(a+1,a+n+1,cmp1);
	int t=sqrt(n);
	for(int i=1;i<=t;i++){
		l[i]=(i-1)*t+1;
		r[i]=i*t;
	}
	if(r[t]<n) l[t+1]=r[t]+1,r[++t]=n;
	for(int i=1;i<=t;i++){
		maxd[i]=a[r[i]].d;
		sort(a+l[i],a+r[i]+1,cmp2);
		for(int j=l[i];j<=r[i];j++) pos[j]=i;
	}
	q.push(0);
	int ans=0;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=1;i<=t;i++){
			if(maxd[i]>a[u].r){
				for(int j=l[i];j<=r[i];j++)
					if(!vis[j] && a[j].d<=a[u].r && a[j].m<=a[u].p)
						q.push(j),vis[j]=1,ans++;
				break;
			}
			else{
				while(l[i]<=r[i] && a[l[i]].m<=a[u].p){
					if(!vis[l[i]]) q.push(l[i]),vis[l[i]]=1,ans++;
					l[i]++;
				}
			}
		}
	}
	cout<<ans;
	return 0;
}
```
