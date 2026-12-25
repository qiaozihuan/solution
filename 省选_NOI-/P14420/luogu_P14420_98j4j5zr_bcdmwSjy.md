提供一种时间复杂度为 $O(n\sqrt n)$ 的在线分块做法，不过常数稍大，比回滚莫队跑的慢一些。

我们先将序列离散化，再分为 $B$ 块，维护 $sum_{i,j}$ 表示前 $i$ 块中数字 $j$（离散化后）出现的次数，时间复杂度为 $O(\frac{n^2}B)$。

接下来，维护 $maxn_{i,j}$ 表示从第 $i$ 块到第 $j$ 块里“重要度”最大的事件的**事件类型**。$maxn_{i,j}$ 可直接继承 $maxn_{i,j-1}$ 的值，也可以枚举第 $j$ 块中出现的事件计算，取最大值即可，时间复杂度为 $O(\frac{n^2}B)$。

查询时如果左右端点在同一个块中，开桶暴力计算即可，时间复杂度为 $O(B)$。

如果左右端点不在一个块内，中间的整块利用之前求出的 $maxn$ 数组直接获取答案，两侧的零散部分也可以直接暴力计算，时间复杂度为 $O(B)$。

总时间复杂度为 $O(\frac{n^2}B+qB)$，假设 $n,q$ 同级，则 $B$ 取 $\sqrt n$ 时最优，总时间复杂度为 $O(n\sqrt n)$，可以通过调整块长来减小一些常数。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

int n,q,len,blocks;
ll a[100001],b[100001],id[100001],cnt[100001],sum[400][100001],maxn[400][400];
auto left(int x)->int{return (x-1)*len+1;};
auto right(int x)->int{return min(n,x*len);};

ll query(int l,int r){
	int s=id[l],e=id[r];
	ll m=0;
	if (s==e){
		for (int i=l;i<=r;i++) cnt[a[i]]++;
		for (int i=l;i<=r;i++) m=max(m,cnt[a[i]]*b[a[i]]);
		for (int i=l;i<=r;i++) cnt[a[i]]=0;
	}else{
		for (int i=l;id[i]==s;i++) cnt[a[i]]++;
		for (int i=r;id[i]==e;i--) cnt[a[i]]++;
		ll tmp=maxn[s+1][e-1];
		m=(sum[e-1][tmp]-sum[s][tmp])*b[tmp];
		for (int i=l;id[i]==s;i++) m=max(m,(cnt[a[i]]+sum[e-1][a[i]]-sum[s][a[i]])*b[a[i]]);
		for (int i=r;id[i]==e;i--) m=max(m,(cnt[a[i]]+sum[e-1][a[i]]-sum[s][a[i]])*b[a[i]]);
		for (int i=l;id[i]==s;i++) cnt[a[i]]=0;
		for (int i=r;id[i]==e;i--) cnt[a[i]]=0;
	}
	return m;
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>q;
	len=sqrt(n);
	blocks=ceil(1.0*n/len);
	for (int i=1;i<=n;i++){
		cin>>a[i];
		id[i]=(i-1)/len+1;
		b[i]=a[i];
	}
	sort(b+1,b+n+1);
	int le=unique(b+1,b+n+1)-b-1;
	for (int i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+le+1,a[i])-b;
	}
	for (int i=1;i<=blocks;i++){
		for (int j=left(i);j<=right(i);j++) sum[i][a[j]]++;
		for (int j=1;j<=n;j++) sum[i][j]+=sum[i-1][j];
	}
	for (int i=1;i<=blocks;i++){
		for (int j=i;j<=blocks;j++){
			ll maxi=maxn[i][j-1],m=(sum[j][maxi]-sum[i-1][maxi])*b[maxi];
			for (int k=left(j);k<=right(j);k++){
				ll tmp=(sum[j][a[k]]-sum[i-1][a[k]])*b[a[k]];
				if (tmp>m){
					m=tmp;
					maxi=a[k];
				}
			}
			maxn[i][j]=maxi;
		}
	}
	for (int i=1;i<=q;i++){
		int l,r;
		cin>>l>>r;
		cout<<query(l,r)<<"\n";
	}
	return 0;
}
```
