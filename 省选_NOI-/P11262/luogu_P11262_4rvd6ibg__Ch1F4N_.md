非常好的哈希题。

考虑随机 $100$ 次，每次给每个数附上 $0$ 或者 $1$ 的随机权值，然后考察两个区间的哈希值（区间内数的权值和）差的绝对值，如果这 $100$ 次中两个区间的哈希值差的绝对值只出现了 $1$ 和 $0$ 并且一定出现了 $1$ 就认为其合法。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5+114;
int answer[maxn],l[maxn][2],r[maxn][2];
int ans[maxn];
int pre[maxn];
int a[maxn],b[maxn],n,m;
int w[maxn];
mt19937 rd(time(0));
void work(){
	for(int i=1;i<=n;i++) w[i]=rd()%2;
	for(int i=1;i<=n;i++) pre[i]=pre[i-1]+w[a[i]];
	for(int i=1;i<=m;i++){
		int sum1=pre[r[i][0]]-pre[l[i][0]-1],sum2=pre[r[i][1]]-pre[l[i][1]-1];
		if(abs(sum1-sum2)>1) answer[i]=1;
		if(abs(sum1-sum2)==1) ans[i]=1;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i],b[i]=a[i];
	sort(b+1,b+n+1);
	for(int i=1;i<=n;i++){
		int l=1,r=n+1;
		while(l+1<r){
			int mid=(l+r)>>1;
			if(a[i]>=b[mid]) l=mid;
			else r=mid;
		}
		a[i]=l;
	}
	for(int i=1;i<=m;i++) cin>>l[i][0]>>r[i][0]>>l[i][1]>>r[i][1];
	for(int i=1;i<=100;i++) work();
	for(int i=1;i<=m;i++){
		if(ans[i]==0||answer[i]==1) cout<<"NE\n";
		else cout<<"DA\n";
	}
	return 0;
}
```

考虑下为什么这是正确的，不妨令两个区间内的数构成的可重集合分别为 $S_1,S_2$，每次从两个集合中同时删去一个相同的数直到两个集合无交，此时我们要判断的就是 $|S_1|$ 是否恰好为 $1$，显然当 $|S_1|$ 恰好为 $1$ 时每次有 $\frac{1}{2}$ 的概率哈希值差为 $0$，有 $\frac{1}{2}$ 的概率哈希值差为 $1$，当 $|S_1|$ 为 $0$ 时每次哈希值必会相同，当 $|S_1| \geq 2$ 时至少有 $\frac{1}{8}$ 的概率使得哈希值差大于 $1$，因此随机 $100$ 次后错误概率降到了极低的范围。
