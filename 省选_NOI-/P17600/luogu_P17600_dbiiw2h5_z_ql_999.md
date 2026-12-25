一句话题解：

1.考虑把所有的色块尽可能隔一行放一行，在所有奇数行中放尽可能多种的色块。

2.剩余的色块每个最多产生 $2$ 的代价，且 $n$ 是偶数时恰好有一个产生 $1$ 的代价。

可以证明，这样达到了下界。

**下面给出具体实现和证明**：

容易证明，在操作 1. 之后，由于总共恰好有 $n$ 行，那么只含一个色块的奇数行数量必然大于等于剩余色块数量，且只在 $n$ 为偶数时取等。

我们按奇数行所含的色块个数降序排序，然后把剩余的填不进去的色块插入到色块数为 $1$ 的奇数行之间，上下相邻的奇数行一定和插入的行都有重叠，否则这个色块已经被插入到了奇数行。所以代价为 $2$。$n$ 是偶数时处于边界的偶数行只有一个相邻奇数行，所以代价为 $1$。

而且这样构造也达到了下界，因为最后剩余的插到偶数行的色块一定和各奇数行色块有交。但是不一定和偶数行色块有交。但是注意，若和偶数行色块无交，我们一定把它们一起放到奇数行，来代替一个只有 $1$ 个色块的奇数行，所以这种情况不会出现。

而其它的色块不产生贡献，所以达到下界。

关于如何给奇数行填充尽可能多的色块，我们贪心，把所有色块按右端点排序，然后选当前奇数行里，填到的小于当前色块的左端点的最大的右端点，在后面接入当前色块（无法接入就跳过），可以用 set 与其自带二分实现，这是经典问题，容易证明这样最优。

赛时代码：


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10;
int nm[N];
struct node{
	int l,r,ys;
}a[N];
int rel[N],p[N],b[N],nw[N];
bool cmp(int a,int b){
	return nm[a]>nm[b];
}
bool cmp1(node a,node b){
	if(a.r==b.r) return a.l<b.l;
	return a.r<b.r;
}
int main(){
	int T;cin>>T;
	while(T--){
		int n;cin>>n;
		for(int i=0;i<=n+1;i++) rel[i]=nm[i]=p[i]=b[i]=nw[i]=0;
		for(int i=1;i<=n;i++){
			cin>>a[i].l>>a[i].r;
			a[i].ys=i;
		}
		sort(a+1,a+n+1,cmp1);
		int m=n/2+(n&1);
		set<pair<int,int> > s; 
		for(int i=1;i<=m;i++) rel[i]=0,s.insert({0,i});
		for(int i=1;i<=n;i++){
			auto it=s.lower_bound({a[i].l,0});
			if(it!=s.begin()) it--;
			else continue;
			auto t1=*it;
			int flg=1;
			while(t1.first!=rel[t1.second]){
				s.erase(t1);
				it=s.lower_bound({a[i].l,0});
				if(it!=s.begin()) it--;
				else{
					flg=0;break;
				}
				t1=*it;
			}
			if(!flg) continue;
			int l=t1.first,id=t1.second;
			if(a[i].l>l) nm[id]++,rel[id]=a[i].r,p[a[i].ys]=id,s.erase(t1),s.insert({a[i].r,id});
		}
		vector<int> t;
		int cnt=0;
		for(int i=1;i<=n;i++){
			if(!p[i]) ++cnt,t.push_back(i);
		}
		for(int i=1;i<=m;i++) b[i]=i;
		sort(b+1,b+m+1,cmp);
		for(int i=1;i<=m;i++) nw[b[i]]=i;
		for(int i=1;i<=n;i++){
			if(p[i]>0) p[i]=nw[p[i]]*2-1;
		}
		int ans=0,j=0;
		for(int i=2;i<=m;i++){
			if(nm[b[i]]==1&&nm[b[i-1]]==1&&cnt) ans+=2,cnt--,p[t[j]]=(i-1)*2,j++; 
		}
		if(cnt) ans+=2,p[t[t.size()-1]]=n;
		if(n%2==0&&ans>0) ans--,p[t[t.size()-1]]=n;
		cout<<ans<<"\n";
		for(int i=1;i<=n;i++){
			cout<<p[i]<<" ";
		}
		cout<<"\n";
	}
	return 0;
}
```
