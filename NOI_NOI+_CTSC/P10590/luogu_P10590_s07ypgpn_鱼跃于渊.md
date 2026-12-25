## 题意
有 $N$ 块磁石，每块磁石有一个五元组 $(x,y,m,p,r)$，$x,y$ 表示其坐标，$m$ 是磁石的质量，$p$ 是磁力，$r$ 是吸引半径。  
磁石 $A$ 要吸引磁石 $B$ 需要满足两个条件：
1. $AB$ 的距离小于等于 $A$ 的吸引半径。
2. $B$ 的质量小于等于 $A$ 的磁力。
  
你持有一块磁石，在 $(x_0,y_0)$ 处，并且可以更换手中的磁石。  
问：你最多能获得多少磁石呢？（最初持有的磁石不算）
## 做法
一块分块好题。  
首先如果没有更换磁石这个条件，那这道题就是一个经典的二维偏序问题。  
但有这个条件就麻烦了，本人才疏学浅，想不到什么有效的数据结构。  
让我们想想，既然数据结构似乎行不通，先考虑显然的 bfs 暴力，时间复杂度是 $O(N^2)$ 的。  
那么有什么优化方法吗？有，即优雅的暴力——分块！  
我们首先按距离把所有磁石排个序，然后分块，记录每块内的最大距离，分完后在每个块内都按质量排个序。  
排完序后我们可以发现：通过每块距离单调性和最大距离，我们总可以找到一个位置 $p$，使得 $p$ 之前的所有块都满足条件 $1$，而 $p$ 这块中可能也存在能被吸引的磁石。  
对于前面的所有块，因为我们使得块内元素的质量也是单调的，所以可以通过维护一个指针，指向块内质量最小且未被吸引的磁石。这样每次查询时就可以直接从这里开始往后扫，节省时间。  
对于这个可能存在可被吸引磁石的块，我们直接暴力扫过去就可以了。  
这其实上就是分块“整体维护，块内暴力”思想的体现，时间复杂度也是常见的 $O(n \sqrt n)$。  
**tips**：  
1. 其实先按距离排序和先按质量排序都是可以的，没有什么显著影响。
2. 注意这题的距离指的是欧几里得距离，要用勾股定理来求。
3. 注意要标记一下每块磁石是否入队。对于有些写法，不这样做会导致答案统计错误。  
  
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=250005;
struct stone{
	int dis,m,p,r;
}st[N];
bool cmp1(const stone &x,const stone &y){
	return x.dis<y.dis;
}
bool cmp2(const stone &x,const stone &y){
	return x.m<y.m;
}
int sx,sy,p,r,n,ans;
int k,tot,L[N],R[N],belong[N],MX[N];
bool vis[N];
queue <stone> q;
void build(){
	k=sqrt(n);tot=(n-1)/k+1;
	for(int i=1;i<=n;i++)
		belong[i]=(i-1)/k+1;
	for(int i=1;i<=tot;i++){
		L[i]=(i-1)*k+1;
		R[i]=i*k;
	}
	R[tot]=n;
	for(int i=1;i<=tot;i++){
		MX[i]=st[R[i]].dis;
		sort(st+L[i],st+R[i]+1,cmp2);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>sx>>sy>>p>>r>>n;
	for(int i=1,x,y,m,p,r;i<=n;i++){
		cin>>x>>y>>m>>p>>r;
		st[i]={ceil(sqrt(1.0*(sx-x)*(sx-x)+1.0*(sy-y)*(sy-y))),m,p,r};
	}
	sort(st+1,st+n+1,cmp1);
	build();
	q.push({0,0,p,r});
	while(!q.empty()){
		stone x=q.front();q.pop();
		for(int i=1;i<=tot;i++){
			if(MX[i]<=x.r){
				while(L[i]<=R[i]&&st[L[i]].m<=x.p){
					if(!vis[L[i]]){
						q.push(st[L[i]]);
						ans++;
						vis[L[i]]=1;
					}
					L[i]++;
				}
			}else{
				for(int j=L[i];j<=R[i];j++){
					if(!vis[j]&&st[j].dis<=x.r&&st[j].m<=x.p){
						q.push(st[j]);ans++;vis[j]=1;
					}
				}
				break;
			}
		}
	}
	cout<<ans<<'\n';
    return 0;
}
```
