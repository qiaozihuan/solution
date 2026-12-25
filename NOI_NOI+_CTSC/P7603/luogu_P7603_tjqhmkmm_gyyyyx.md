的确是第一次见折半警报器 trick，顺便也算半个学习笔记了。

最朴素的想法是先把所有数的质因数筛出来，每次闹鬼了就暴力维护会被影响到的房间，然后把每个还没响的监控器单独拎出来，看一下哪些会响。

由于 $2\times 3\times 5\times 7\times 11\times 13\times17>10^5$，所以 $10^5$ 范围内的数字的质因数个数最多只有 $6$ 个，所以暴力维护被影响的房间和对于一个监控器计算其监控到闹鬼次数只是常数级别的。

我们发现每个警报器只会响一次，所以考虑让每个监控器被拎出来的次数尽可能少。

这时就能用折半警报器 trick，将每个监控器的阈值平均分到其能监控到的房间上，若一个房间闹鬼次数达到这个平均阈值，则将这个监控器拎出来判断是否会响。

具体的，若一个监控器的阈值为 $B$，其能监控 $k$ 个房间，则当且仅当 $k$ 个房间中存在一个房间闹鬼次数达到 $\lceil\frac{B}{K}\rceil$ 时才将监控器拎出来。

为什么这样做是对的呢？

首先我们知道对于一个序列 $a_{1\sim n}$，若 $\sum a_i\geq K$，则 $\exist i,a_i\geq \frac{K}{n}$，因此这个 trick 是有正确性的。

但这样的时间复杂度依旧不对。

我们可以考虑如果拎出来的监控器不会响，则将阈值减去已经监控到的闹鬼次数。

这样的话阈值 $B$ 每次会变成 $(1-\frac{1}{k})B$，其中 $k$ 为能监控到的房间数量。

由于 $k\leq 6$，那 $B$ 至少也会变成 $\frac{5}{6}B$，这样的操作最多只有 $\log_{\frac{5}{6}}V$（$V$ 为值域）。

也就是说我们最多只会把一个监控器领出来 $O(\log V)$ 次就能把这个监控器扔掉了。

之后考虑如何实现。

可以对于每个房间开一个优先队列，里面塞会监控到当前房间的监控器，以当前房间闹鬼次数和阈值平均值的差值作为优先级。

然后每次遍历闹鬼的房间，把差值更小的监控器拎出来判断是否会响，会响的扔掉，不会响的把阈值减去闹鬼次数后再塞回去。

注意评论区里的 HACK，要把不会响的监控器先记录下来去重，然后遍历完所有闹鬼房间后一并塞回去。

注意监控器监控到的闹鬼次数是按安装监控器之后开始算的，所以要减去安装之前的闹鬼次数。

代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define N 100005
using namespace std;
int n,m,tot,pos[N];
LL c[N],lim[N];
bool ban[N];
vector <int> p[N];
struct Moni{
	int id;LL delta;
	bool operator < (const Moni&x) const {
		return delta>x.delta;
	}
};
priority_queue <Moni> Q[N];
set <int> ans,now;int len;
int main(){
	scanf("%d%d",&n,&m);
	for(int i(2);i<=n;++i)
		if(p[i].empty())
			for(int j(i);j<=n;j+=i)
				p[j].push_back(i);
	while(m--){
		int op,x;LL y;
		scanf("%d%d%lld",&op,&x,&y);y^=len;
		if(op){
			lim[++tot]=y;pos[tot]=x;
			if(!y){ans.insert(tot);continue;}
			LL o((y-1)/p[x].size()+1);
			for(auto k:p[x]){
				lim[tot]+=c[k];
				Q[k].push((Moni){tot,o+c[k]});
			}
		}
		else{
			now.clear();
			for(auto k:p[x]){
				c[k]+=y;
				while(!Q[k].empty()){
					Moni u(Q[k].top());Q[k].pop();
					if(ban[u.id]) continue;
					if(u.delta<=c[k]) now.insert(u.id);
					else{Q[k].push(u);break;}
				}
			}
			for(auto k:now){
            	LL sum(0);
				for(auto t:p[pos[k]]) sum+=c[t];
				if(sum>=lim[k]){
					ban[k]=1;
					ans.insert(k);
				}
				else{
					LL o((lim[k]-sum-1)/p[pos[k]].size()+1);
					for(auto t:p[pos[k]]) Q[t].push((Moni){k,o+c[t]});
				}
			}
			printf("%d",len=ans.size());
			for(auto k:ans) printf(" %d",k);
			puts("");ans.clear();
		}
	}
	return 0;
}
```
