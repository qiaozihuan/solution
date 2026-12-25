很抱歉如果您的做法可能有点丑陋，可能会导致您无法通过此题，您的做法复杂度错误但实现美丽，可能会导致您通过此题，此题时间限制已经做过了调整，选择了皆大欢喜的放大家都过。

### 算法1

我会读题！

注意到一个 $a_i$ 是有贡献的当且仅当 $a_i$ 是 $[l,i]$ 这个区间的前 $k$ 小，按题意模拟即可，期望得分 $5$ 分。

### 算法2

我会扫描线和观察！

注意到贡献区间具有一定单调性，我们可以对于每个 $i$ 找到最左端的贡献 $l$，当 $k$ 较小且 $a$ 序列随机生成的时候可以暴力找到，若按照值的顺序插入维护列表可能会有更优秀的实际情况，此时配合一次扫描线去寻找答案，期望得分 $30$ 分，比较优秀的实现配合上比较水的数据可能得到 $50$ 分。

### 算法3

火箭配毛毛虫。

从左往右开始插入每一个值，想象自己有一个下标为权值数组，数组每个位置存该权值出现的下标（还没出现下标设置为 $0$），对于插入一个新点后的最左端贡献位置查询相当于一个区间第 $k$ 大，单点修改区间 $k$ 大问题，可以使用树套树或者整体二分维护，期望得分 $50$ 分，如果通过了请联系我。

### 算法4

由于这个题是一个排列，不妨考虑按照值的大小依次插入每个数，对于一个位置 $i$ 找到最前面的位置 $l$，就相当于找到一个最小的 $l$ 使得 $[l,i]$ 的和是 $k$，使用树状数组倍增或者线段树二分进行预处理，然后再扫描线去对于答案求解即可，如果先二分再树状数组有可能无法通过。

期望得分 $100$ 分。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
const int N=1e6;
int n,k,q,a[N+5],b[N+5],ans[N+5],ln[N+5];
int head[N+5],nxt[N+5],cnt;
pii rec[N+5];
struct BIT{
	#define lowbit(x) (x&(-x))
	int c[N+5];
	inline void add(int pos,int num){
		for(int i=pos+1;i<=n+1;i+=lowbit(i)) c[i]+=num;
		return;
	}
	inline int query(int pos){
		int ret=0; pos++;
		for(int i=pos;i;i-=lowbit(i)) ret+=c[i];
		return ret;
	}
	inline int find(int val){
		int ret=0;
		for(int i=19;i>=0;i--){
			if(ret+(1<<i)<=n+1&&c[ret+(1<<i)]<=val) ret+=(1<<i),val-=c[ret];
		}
		return ret;
	}
	inline void clearup(){for(int i=1;i<=n+1;i++) c[i]=0; return;}
}bit;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>k>>q; int l,r;
	for(int i=1;i<=n;i++) cin>>a[i],b[a[i]]=i;
	for(int i=1;i<=n;i++){
		bit.add(b[i],1);
		int x=bit.query(b[i]);
		if(x>k) ln[b[i]]=bit.find(x-k-1)+1;
	}
	bit.clearup();
	for(int i=1;i<=q;i++) cin>>l>>r,nxt[++cnt]=head[r],head[r]=cnt,rec[cnt]={l,i};
	for(int i=1;i<=n;i++){
		bit.add(ln[i],1),bit.add(i+1,-1);
		for(int j=head[i];j;j=nxt[j]){
			int l=rec[j].first,cod=rec[j].second;
			ans[cod]=bit.query(l);
		}
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
	return 0;
}
```
