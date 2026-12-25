挺水的紫题。

首先，暴力 n 方大家都写的出来吧。

暴力预处理出对于城市小 A 和小 B 开往的下一个城市。

询问直接暴力跳就行了。

但是数据范围开到了 $10^5$。

首先，我们把预处理对于城市小 A 和小 B 开往的下一个城市的过程先优化。

每次求的是离一个数 $h$ 海拔最近的城市。

我们可以先把比 $h$ 大的前两个和比 $h$ 小的后两个用 `set` 和 `lower_bound` 维护并查询。

取最优和次优的就行了。

查询中暴力跳的过程没有修改，所以非常好想到去用倍增优化。

设 $f_{i,j}$ 为从 $i$ **开始**走 $2^j$ 天，能走到哪个城市，最开始只需初始化 $f_{i,0}$ 和 $f_{i,1}$ 去倍增即可。

接着我们可以表示从 $i$ **开始**走 $2^j$ 天小 $A$ 走的距离和 $B$ 走的距离。

然后直接倍增就行了，这就是一个倍增基础题。

这题的难点在于写代码，调代码，思维算简单的了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,h[100010];
set<int>s;
int na[100010],nb[100010];
int f[100010][18],la[100010][18],lb[100010][18];
unordered_map<int,int>mp;
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>h[i],mp[h[i]]=i;
	s.insert(h[n]);
	for(int i=n-1;i>=1;i--){
		set<int>::iterator it=s.lower_bound(h[i]);
		vector<int>hxx;
		if(it!=s.end()){
			hxx.push_back(*it);
			if(next(it)!=s.end()) hxx.push_back(*next(it));
		}
		if(it!=s.begin()){
			hxx.push_back(*prev(it));
			if(prev(it)!=s.begin()) hxx.push_back(*prev(prev(it)));
		}
		sort(hxx.begin(),hxx.end());
		if(hxx.size()>1){
			int p=0,q=0;
			for(int j=1;j<hxx.size();j++) if(abs(h[i]-hxx[j])<abs(h[i]-hxx[p])) p=j;
			if(p==0) q=1;
			for(int j=1;j<hxx.size();j++) if(abs(h[i]-hxx[j])<abs(h[i]-hxx[q]) && p!=j) q=j;
			na[i]=mp[hxx[q]],nb[i]=mp[hxx[p]];
		}
		else nb[i]=mp[hxx[0]];
		s.insert(h[i]);
	}
//	for(int i=1;i<=n;i++) cout<<na[i]<<" "<<nb[i]<<'\n';
	for(int i=1;i<=n;i++) f[i][0]=na[i],f[i][1]=nb[na[i]];
	for(int k=2;k<=17;k++) for(int i=1;i<=n;i++) f[i][k]=f[f[i][k-1]][k-1];//倍增处理能到的城市 
	for(int i=1;i<=n;i++) la[i][1]=la[i][0]=abs(h[i]-h[na[i]]),lb[i][0]=0,lb[i][1]=abs(h[na[i]]-h[nb[na[i]]]);
	for(int k=2;k<=17;k++) for(int i=1;i<=n;i++)
		la[i][k]=la[i][k-1]+la[f[i][k-1]][k-1],lb[i][k]=lb[i][k-1]+lb[f[i][k-1]][k-1];//倍增处理城市的 a,b 的开车长度 
	int askx,city=0;
	double ans=1e15;
	cin>>askx;
	for(int i=1;i<=n;i++){
		int lena=0,lenb=0,x=i,cnt=0;
		for(int p=17;p>=0;p--){
			if(!f[x][p] || lena+lenb+la[x][p]+lb[x][p]>askx) continue;
			lena+=la[x][p],lenb+=lb[x][p],cnt+=(1<<p),x=f[x][p];
		}
		if(lenb!=0){
			if(fabs(double(lena)/lenb-ans)<1e-9 && h[i]>h[city]) city=i;
			if(double(lena)/lenb<ans) ans=double(lena)/lenb,city=i;
		}
	}
	cout<<city<<"\n";
	int q;
	cin>>q;
	while(q--){
		int i,askx;
		cin>>i>>askx;
		int lena=0,lenb=0,x=i,cnt=0;
		for(int p=17;p>=0;p--){
			if(!f[x][p] || lena+lenb+la[x][p]+lb[x][p]>askx) continue;
			lena+=la[x][p],lenb+=lb[x][p],cnt+=(1<<p),x=f[x][p];
		}
		cout<<lena<<" "<<lenb<<"\n"; 
	}
	return 0;
}
```
