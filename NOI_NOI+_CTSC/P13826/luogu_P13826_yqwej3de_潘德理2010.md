看到矩形，考虑扫描线。问题转化为，对于每个 $i$，执行 $y=i$ 上的所有操作（区间 $+1$ 或 $-1$）后，将值为 $m$ 的倍数的位置统计到答案中。

发现，我们需要求 $m,2m,3m,\cdots,km$ 的答案，而且数据范围保证 $m \ge \sqrt n$。又有，两个 $m$ 的倍数之间至少间隔 $m$。所以我们可以考虑每经过 $\left \lfloor\frac{m-1}{2}  \right \rfloor $ 次操作就重构整个数据结构，在重构时确定每个位置在接下来的操作中可能变成哪个 $m$ 的倍数（在 $\left \lfloor\frac{m-1}{2}  \right \rfloor $ 次操作内，每个位置可能变成的 $m$ 的倍数是唯一的，即离它最近的 $m$ 的倍数）。

然后考虑修改操作怎么处理。这么麻烦的东西显然不是树形数据结构可以解决的，考虑分块。

**下文所指“统计答案”即统计所有数中的 $m$ 的倍数并将之记录到答案中。**

由于统计答案至少需要 $O(n)$ 的时间复杂度，所以我们不能真的对于每个 $y=i$ 都统计。我们可以考虑，统计答案时不直接统计，而是给每个块打一个“此时应该统计答案”的标记。

重构一个块时，将这个块上的标记一并计算，并修改其中的元素，以及确定接下来每个元素在 $\left \lfloor\frac{m-1}{2}  \right \rfloor $ 次操作内可以变为的 $m$ 的倍数。

**具体实现方法**：我们给每个块开一个 vector 记录其标记。对于整块修改，我们放入一个加法标记。如果当前 $y=i$ 的所有操作都已执行完毕，我们再给每个块放入一个统计标记。对于散块修改，操作前直接重构对应块，然后暴力修改即可。

时间复杂度 $O(n\sqrt n)$。

:::error[代码]

- 由于以上文字是我对思路的重新整理，所以不保证以上所述的做法与代码中的做法完全相同。

- 代码已经尽力卡常，但是仍然不保证代码可以通过。

```cpp
#include<bits/stdc++.h>
#define y1 y111
using namespace std;
typedef long long ll;
const int N=3e5+5,b=547;
int reb_tim;
vector<array<int,3>> a[N];
int n,m,cnt;
int c[N],to[N],tg[N],val[N];
ll ans[N];
vector<int> op[N];
void rep(int x){
	int now=0,delta=0;
	vector<int> rec;
	for(int i:op[x]){
		now-=i;
		if(now<0) now+=m;
		if(now>=m) now-=m;
		delta+=i;
		val[now]++;
		rec.push_back(now);
	}
	int l=b*x,r=min(b*(x+1)-1,n-1);
	for(int j=l;j<=r;j++){
		ans[to[j]]+=val[c[j]%m];
	}
	op[x].clear();
	for(int j:rec){
		val[j]=0;
	}
	for(int j=l;j<=r;j++){
		c[j]+=delta+tg[x];
		int u=c[j]%m;
		if(u<=m-u) to[j]=c[j]/m;
		else to[j]=c[j]/m+1;
	}
	tg[x]=0;
}
void rebuild(){
	for(int i=0;i<=(n-1)/b;i++){
		rep(i);
	}
}
void sol1(){
	int cnt[10][10]={};
	for(int i=1;i<=n;i++){
		int x1,x2,y1,y2;
		cin>>x1>>x2>>y1>>y2;
		x1--,x2--,y1--,y2--;
		x2--,y2--;
		for(int j=x1;j<=x2;j++){
			for(int k=y1;k<=y2;k++){
				cnt[j][k]++;
			}
		}
	}
	for(int j=0;j<n;j++){
		for(int k=0;k<n;k++){
			ans[cnt[j][k]]++;
		}
	}
	for(int i=m;i<=n;i+=m){
		cout<<ans[i]<<"\n";
	}
	exit(0);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>m;
	if(n<=5){
		sol1();
	}
	reb_tim=max(1,(m-1)/2);
	for(int i=1;i<=n;i++){
		int x1,x2,y1,y2;
		cin>>x1>>x2>>y1>>y2;
		x1--,x2--,y1--,y2--;
		x2--,y2--;
		a[y1].push_back({x1,x2,1});
		a[y2+1].push_back({x1,x2,-1});
	}
	int cnt=0;
	for(int h=0;h<n;h++){
		for(auto [l,r,k]:a[h]){
			if((++cnt)%reb_tim==0){
				rebuild();
			}
			int bl=l/b,br=r/b;
			if(bl==br){
				rep(bl);
				for(int j=l;j<=r;j++){
					c[j]+=k;
				}
				continue;
			}
			rep(bl);
			for(int j=l;j<(bl+1)*b;j++){
				c[j]+=k;
			}
			for(int j=bl+1;j<br;j++){
				tg[j]+=k;
			}
			rep(br);
			for(int j=br*b;j<=r;j++){
				c[j]+=k;
			}
		}
		for(int i=0;i<=(n-1)/b;i++){
			op[i].push_back(tg[i]);
			tg[i]=0;
			if(op[i].size()>=5e4) rebuild();
		}
	}
	rebuild();
	for(int i=1;i<=n/m;i++){
		cout<<ans[i]<<"\n";
	}
}
```


:::
