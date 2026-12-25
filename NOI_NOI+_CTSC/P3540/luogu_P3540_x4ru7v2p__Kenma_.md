# P3540 解题报告

## 前言

模拟赛 T3。

很不错的性质题，写起来也有一定难度。

感觉很 OI。

## 思路分析

首先，我们把目标序列记为 $a$，把给出的序列记为 $x$。

钦定 $a,x$ 都是单调不降的。

不难发现：

$$x_1=a_1+a_2$$

$$x_2=a_1+a_3$$

然后考虑如果确定了 $a_2+a_3$ 的值，那么 $a_1,a_2,a_3$ 都是确定的了。

当 $a_1,a_2,a_3$ 的值都确定后，我们把 $a_1,a_2,a_3$ 两两相加的和从 $x$ 中删去，这样，序列 $x$ 中最小的元素是 $a_1+a_4$，这样就能确定 $a_4$ 的值。

以此类推，当 $i \ge 3$ 时，$a_1,a_2,a_3,\cdots,a_i$ 的值能够唯一确定 $a_{i+1}$ 的值。

因此，当 $a_1,a_2,a_3$ 的值确定时，整个序列 $a$ 是唯一的。

再推得，当 $a_2+a_3$ 的值确定时，整个序列 $a$ 是唯一的。

所以只需要枚举 $a_2+a_3$ 的值，然后模拟上面求解的过程，判断求解出的 $a$ 是不是合法即可。

整体复杂度 $O(n^3\log m)$。

## 代码实现

这道题不用按字典序排序什么的，代码写了是因为模拟赛有要求。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,ans,a[1000005],b[1000005],dfn[1000005];
multiset<int> s;
map<int,int> mp;
vector<int> v[1000005];
bool cmp(int x,int y){
	return x<y;
}
bool cmp2(int x,int y){
	for(int i=0;i<v[x].size();i++){
		if(v[x][i]>v[y][i]) return true;
		if(v[x][i]<v[y][i]) return false;
	}
	return true;
}
signed main(){
	//freopen("data3.in","r",stdin);
	//freopen("WA3.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	m=n*(n-1)/2;
	for(int i=1;i<=m;i++){
		cin>>a[i];
	}
	sort(a+1,a+m+1);
	for(int i=3;i<=n;i++){
		int k=a[i];
		if(mp.count(k)){
			continue;
		}
		mp[k]=1;
		b[1]=(a[1]+a[2]-k)/2;
		if(b[1]<=0) break;
		s.clear();
		for(int j=3;j<=m;j++){
			s.insert(a[j]);
		}
		s.erase(s.find(k));
		b[2]=a[1]-b[1];
		b[3]=a[2]-b[1];
		if(b[2]<=0 || b[3]<=0) continue;
		bool flag=false;
		for(int j=4;j<=n;j++){
			b[j]=(*s.begin())-b[1];
			if(b[j]<=0){
				flag=true;
				break;
			}
			for(int t=1;t<j;t++){
				if(s.find(b[t]+b[j])==s.end()){
					flag=true;
					break;
				}
				s.erase(s.find(b[t]+b[j]));
			}
			if(flag){
				break;
			}
		}
		if(flag){
			continue;
		}
		ans++;
		for(int j=1;j<=n;j++){
			v[ans].push_back(b[j]);
		}
	}
	for(int i=1;i<=ans;i++){
		sort(v[i].begin(),v[i].end(),cmp);
	}
	for(int i=1;i<=ans;i++) dfn[i]=i;
	sort(dfn+1,dfn+1+ans,cmp2);
	cout<<ans<<'\n';
	for(int i=1;i<=ans;i++){
		for(int j=0;j<v[dfn[i]].size();j++){
			cout<<v[dfn[i]][j]<<' ';
		}
		cout<<'\n';
	}
	return 0;
}
```

## 后记

挺有意思的一道题。

可能需要一定的逻辑推理能力。
