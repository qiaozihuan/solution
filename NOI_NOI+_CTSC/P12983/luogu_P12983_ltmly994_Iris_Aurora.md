> 一个隐藏的无向图 $G$，每次可以询问： 
>
> - `T u`：传送到 $u$，交互库会返回点 $u$ 以及 $u$ 的度数。
> - `W`：在目前的位置中的邻边中随便走一条，交互库会返回到达的结点和该节点的度数。 
>
> 在 $8000$ 次询问中估算 $G$ 的边数。假设真实答案为 $E$，你的答案为 $A$，
>
> 则要求 $\frac{2}{3}E\le A\le \frac{4}{3}E$ 对至少对 $90\%$ 的测试点成立。
>
> $1\le n\le 10^5,1\le m\le \frac{n(n-1)}{2}$。

发现如果只是单纯传送 $8000$ 次，很容易多次跳到小点，导致估值变小（比如菊花图/二分图）。

所有考虑随机大约 $4000$ 次，先用 $T$ 传送到某个点，然后再 $W$ 走向某个邻点，这样度数大的点大概率会多次作为均匀随机点邻点被取到，而我们只取其度数贡献答案（如果加入平均值会使得估值偏大）。

记第一次被 $T$ 传送到的点有 $cnt_1$ 个，总度数为 $sum_1$，第一次被 $W$ 走到的点有 $cnt_2$ 个，总度数为 $sum_2$（显然这两个集合没有交集）。

除去第一次被 $W$ 走到的点，我们用第一次被 $T$ 传送到的点度数的平均值估算，那么估算边数就是估算度数和除以 $2$：$\frac{1}{2}((n-cnt_2)\frac{sum_1}{cnt_1}+sum_2)$。

```c++
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define PII pair<int,int>
using namespace std;
const int MAXN = 1e5 + 10;

int n,K,x;
int cnt1=0,cnt2=0;
ll sum1=0,sum2=0;
int id[MAXN];
ll deg[MAXN];
mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());

int main(){
	int Num;
	scanf("%d",&Num);
	while(Num--){
		scanf("%d%d",&n,&K),sum1=sum2=cnt1=cnt2=0;
		FL(i,1,n) id[i]=i,deg[i]=0;
		shuffle(id+1,id+n+1,rnd);
		scanf("%d",&x),scanf("%lld",&deg[x]),cnt1++,sum1+=deg[x];
		FL(i,1,n){
			if(K&&!deg[id[i]]){
				printf("T %d\n",id[i]),fflush(stdout),K--;
				scanf("%d",&x),assert(x==id[i]),scanf("%lld",&deg[id[i]]),cnt1++,sum1+=deg[id[i]];
			}
			if(K){
				puts("W"),fflush(stdout),K--;
				scanf("%d",&x);
				ll prv=deg[x];
				scanf("%lld",&deg[x]);
				if(!prv) cnt2++,sum2+=deg[x];
				else assert(prv==deg[x]);
			}
		}
		printf("E %lld\n",(sum1*(n-cnt2)/cnt1+sum2)/2),fflush(stdout);
	}
}
```
