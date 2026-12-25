### 简要题意

给你一个字符串 $S$，若干个字符串 $s_i$。

求是否能将 $s_i$ 分为两组，每一组的满足 $s_i$ 是 $s_{i+1}$ 的子序列。

特别的，每一组的最后一个要是 $S$ 的子序列。

### Sol

如果 $s_i$ 中存在不是 $S$ 的子序列的字符串则无解。

否则，从最短的字符串开始，贪心的匹配最短的能匹配的字符串。

分类讨论：

1. 如果这个字符串可以接到两组的末尾，并且可以接到当前缓存的末尾，则将其加入缓存。

2. 如果这个字符串可以接到两组的末尾，但是**不可以**接到当前缓存的末尾，则将其加入任意一组，将当前缓存加入另一组并清空。

3. 如果这个字符串只能接到其中一组的末尾，将其接入，并将当前缓存加入另一组并清空。

4. 如果无法加入任何一组，则无解。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e4+5;
string S,s[N];
int n;
bool check(string x,string y){
	int pos=0;
	for(auto c:y)
		if(pos<x.size()&&c==x[pos])
			pos++;
	return pos>=x.size();
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>n>>S;
	for(int i=1;i<=n;i++)cin>>s[i];
	sort(s+1,s+n+1,[](string x,string y){
		return x.size()<y.size();
	});
	for(int i=1;i<=n;i++)
		if(!check(s[i],S))
			cout<<"impossible",exit(0);
	queue<int>a[2],b;
	for(int i=1;i<=n;i++){
		int f0=0,f1=0;
		if(a[0].empty()||check(s[a[0].back()],s[i]))f0=1;
		if(a[1].empty()||check(s[a[1].back()],s[i]))f1=1;
		if(!f0&&!f1)cout<<"impossible",exit(0);
		if(f0&&f1&&(b.empty()||check(s[b.back()],s[i])))
			b.push(i);
		else if(f0&&f1){
			a[0].push(i);
			while(!b.empty())
				a[1].push(b.front()),b.pop();
		}
		else{
			a[f0?0:1].push(i);
			while(!b.empty())
				a[f0?1:0].push(b.front()),b.pop();
		}
	}
	while(!b.empty())
		a[0].push(b.front()),b.pop();
	cout<<a[0].size()<<" "<<a[1].size()<<"\n";
	while(!a[0].empty())
		cout<<s[a[0].front()]<<"\n",a[0].pop();
	while(!a[1].empty())
		cout<<s[a[1].front()]<<"\n",a[1].pop();
}
```
