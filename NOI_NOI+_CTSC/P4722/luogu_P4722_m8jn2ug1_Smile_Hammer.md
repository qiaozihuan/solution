~前言：HLPP 比 Dinic 好写多了。~

## HLPP 的思路
这部分别的大佬写得已经很详细了，蒟蒻大概描述一下。  
和 Dinic 等基于增广路的算法不同，HLPP 可以不保持流守恒性。  
所以我们定义一个点的超额流为流入的流量减去流出的流量。  
如果一个点它的超额流不为零，则称此节点溢出（注意提到溢出点时不包括 $s$ 和 $t$）。  
HLPP 就是通过将溢出点的溢出流推送出去来求最大流。  
为了不让两个点互相推流导致死循环，我们给每个点定义一个高度 $h$，并且只允许 $u$ 向高度为 $h_u-1$ 的点推流。  
### 算法过程
1. 从起始点向周围的点饱和推流。  
2. 将溢出的点加入一个按高度排序的大根堆。  
3. 拿出堆顶的点，并将它向周围点推流，若一个点被推流后变成溢出点则将那个点也加入堆。  
4. 若推流后该点仍然为溢出的点，则将它的高度设为周围有剩余流量的最低的点的高度加一并将它重新加入堆。
5. 若某时堆为空则结束算法。  
### 一些优化
#### 预处理高度
以 $t$ 为初始节点跑一次 bfs，将和 $t$ 的距离设为节点的初始高度。  
#### gap 优化
没用上，咕咕咕。  
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
long long ll[1209][1209],sl[1209],high[1209];
vector<long long>ve[1209];
priority_queue<pair<long long,long long> >cz;
int main(){
	ios::sync_with_stdio(0);
	long long a,b,c,d;
	cin>>a>>b>>c>>d;
	for(long long i=1,x,y,z;i<=b;i++){
		cin>>x>>y>>z;
		ve[x].push_back(y),ve[y].push_back(x);
		ll[x][y]+=z;
	}
	queue<int>q;//预处理高度
	q.push(d);
	while(q.size()){
		int x=q.front();
		q.pop();
		for(auto i:ve[x]){
			if(!high[i]){
				high[i]=high[x]+1;
				q.push(i);
			}
		}
	}
	high[c]=a;
	for(auto i:ve[c]){//从t点饱和推流
		if(ll[c][i]){
			sl[i]=ll[c][i];
			ll[i][c]+=ll[c][i],ll[c][i]=0;
			if(i!=d&&i!=c)cz.push({high[i],i});
		}
	}
	while(cz.size()){//HLPP主代码
		long long x=cz.top().second;
		cz.pop();
		long long mi=1e9;
		for(auto j:ve[x]){
			if(ll[x][j]){
				if(high[j]==high[x]-1){
					long long ts=min(ll[x][j],sl[x]);//推流
					ll[x][j]-=ts,ll[j][x]+=ts,sl[x]-=ts,sl[j]+=ts;
					if(sl[j]==ts&&j!=d&&j!=c)cz.push({high[j],j});
				}
				if(!sl[x])break;
				if(ll[x][j])mi=min(mi,high[j]);//预处理新的高度
			}
		}
		if(sl[x])high[x]=mi+1,cz.push({high[x],x});//重新入堆
	}
	cout<<sl[d];
	return 0;
}
```
## 后话
这个写法我自认为很简单，而且它的常数看起来很小，在未使用任何优化时就可以达到 $1.63$ 秒，加上预处理高度后能达到 $1.28$ 秒。
