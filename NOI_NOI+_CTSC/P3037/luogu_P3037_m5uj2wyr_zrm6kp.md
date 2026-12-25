锻炼思维蛮好的一道题。

一开始不会，看了题解后恍然大悟，这篇题解就当是我的体会了（感谢 @Vocanda 的题解提供的思路）。

第一个询问并不难，直接 Kruskal 一边就行了（~~应该没有人不会 Kruskal 吧~~）。

第二个询问就是，如果有相同边且可以用到最小生成树中去，那么就会有多种最小生成树。

但是，有可能会有边权相同且起点和终点都相同（也就的完全相同的情况），这样，可以能会多算，所以，我们考虑去重。

那么，去重可以不用写自己写，用个 `set` 就行了，每次将相同的放进 `set` 中，就可以自动去重了。

解决了重复的问题后，我们就可以来统计出这个边权相同的边数和会加入生成树的边数，在过程中可以顺便将第一个询问求出，然后分类讨论：

- 如果会加入生成树的只有一条边，那么就是边权相同的所有边都有一种可能，就将答案乘上边权相同的边数。

- 如果会加入生成树的有两条边，那么还会有可能是有两条边完全相同，那么就只有两种情况，那么就将答案乘上 $2$，也有可能没有边完全相同，那么就有三种情况，那么就将答案乘上 $3$。

- 如果三条边都会加入生成树，那么只有一种生成树了，不用考虑。

那么，代码就很好写了。

AC CODE：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1e9+7;
struct node{
	int x,y,w;
	friend bool operator < (node a,node b){
		return a.w<b.w;
	}
}a[100010];
long long n,m,i,j,ret,cnt=1/*后面会乘，所以初始化为1*/,tmp,tmp2,f[1000010];
int getfa(int x){//并查集
	if(x==f[x]){
		return x;
	}return f[x]=getfa(f[x]);
}void merge(int x,int y){
	f[getfa(x)]=getfa(y);
}signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++){
		f[i]=i;
	}for(int i=1;i<=m;i++){
		scanf("%lld%lld%lld",&a[i].x,&a[i].y,&a[i].w);
	}sort(a+1,a+m+1);
	while(i<=m){
		set<pair<int,int> >s;//利用set去重
		j=i,tmp=0,tmp2=0;//tmp表示边权相同的边数，tmp2表示会加入生成树的边数
		while(j<=m&&a[i].w==a[j].w){//边权相同
			int x=min(getfa(a[j].x),getfa(a[j].y)),y=max(getfa(a[j].x),getfa(a[j].y));//保证起点小，终点大
			if(x!=y){//不相同
				tmp++;
				s.insert(make_pair(x,y));//插入
			}j++;
		}while(i<j){
			if(getfa(a[i].x)!=getfa(a[i].y)){//加入生成树
				merge(a[i].x,a[i].y);//合并
				tmp2++;//加入生成树的边数加1
			}i++;			
		}ret+=a[i-1].w*tmp2;//因为这里i=j，所以是i-1
		if(tmp2==1){//只有一条边会加入生成树
			cnt*=tmp;//都有一种可能
			cnt%=mod;
		}else if(tmp2==2){//两条边会加入生成树
			if(tmp==3&&s.size()==2){//实际上有两条边完全相同，2种情况
				cnt*=2;
				cnt%=mod;
			}else if(tmp==3&&s.size()==3){//没有边完全相同，3种情况
				cnt*=3;
				cnt%=mod;
			}
		}		
	}printf("%lld %lld",ret,cnt);
	return 0;
}
```
