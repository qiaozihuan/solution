注意到 $1\le\left\vert T\right\vert\le3$，不得不大分类讨论。

情况是简单的，按长度分为三种大情况：

1. $\left\vert T\right\vert=1$：$T=0$ 和 $T=1$ 等价，不妨设 $T=0$。由于 $S$ 只能翻转，所以只要 $S$ 中有 $0$，那就无解，输出 $-1$，否则输出 $0$。
2. $\left\vert T\right\vert=2$：观察子任务发现简单的是 $T1\ne T2$。若 $T=10$，手模样例发现要把 $1$ 和 $0$ 分开，$1$ 放右边，$0$ 放左边。如何统计翻转次数呢？发现可以求有多少坨 $1$，记得不能算已经在左边的那坨 $1$。$T=01$ 同理。然后是两个都相等。先考虑什么时候无解。不妨设 $T=00$，不难发现要让 $0$ 和 $1$ 分开，刚好有解的情况是 $1001001$，所以如果 $0$ 的数量大于 $1$ 的数量多一，则无解。如果有解的话就要往没个 $00$ 子串中插入一个 $1$，答案就为 $00$ 数量。
3. $\left\vert T\right\vert=3$：继续观察子任务发现最简单的是 $T1\ne T3$ 的情况。我们统计 $S$ 中子串为 $T$ 的数量，发现与 $T1\ne T2$ 相似，出现的次数就是要翻转的次数。再者就是 $T1\ne T2$ 的情况。举个栗子 $01010$，当 $T=010$ 时，至少要翻转一次才能合法，而这里出现了 $2$ 次 $010$。再举个栗子 $0101010$，要翻转 $3$ 次，所以我们统计 $T$ 的数量，答案就为 $\lceil \tfrac{ans}{2}\rceil$。最难的情况就是 $3$ 个全相等。同样考虑无解情况。刚好有解时为 $00010001$，让每两个 $0$ 就要有一个 $1$，所以当 $(c2+1)\times2<c1$ 时无解（$c1$ 和 $c2$ 为 $0$ 和 $1$ 的数量）。有解，目标就是把 $000$ 通过翻转分散到 $1$ 之间。$1$ 之间数量如果为 $0$，则可以分两个，如果为 $1$，则可以分一个。因为次数要最少，所以尽量用能分 $2$ 个 $0$ 的空。如何实现？首先统计两个 $1$ 之间 $0$ 的数量，统计出有 $0$ 个 $0$ 和有 $1$ 个 $0$ 的空隙数量，如果超过两个 $0$，则优先有 $0$ 个 $0$ 的空隙，用完在用有 $1$ 个 $0$ 的空隙，统计次数。

说了这么多，详细实现参考代码（赛时马蜂有些冗杂，请见谅）。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n;
string s,t;
int main(){
	//freopen("4.in","r",stdin);
	//freopen("ans.ans","w",stdout);
	cin>>s>>t;
	n=s.size();
	if(t=="0"){
		int flag=0;
		for(int i=0;i<n;i++){
			if(s[i]=='0'){
				flag=1;
				break;
			}
		}
		if(flag){
			cout<<-1;
		}else{
			cout<<0;
		}
	}else if(t=="1"){
		int flag=0;
		for(int i=0;i<n;i++){
			if(s[i]=='1'){
				flag=1;
				break;
			}
		}
		if(flag){
			cout<<-1;
		}else{
			cout<<0;
		}
	}else if(t=="00"||t=="11"){
		int c1=0,c2=0,ans=0;
		for(int i=0;i<n;i++){
			if(s[i]=='0') c1++;
			else c2++;
		}
		if(t=="00"){
			if(c1>c2+1){
				cout<<-1;
				return 0;
			}else{
				for(int i=1;i<n;i++){
					if(s[i]=='0'&&s[i-1]=='0'){
						ans++;
					}
				}
			}
		}else{
			if(c1+1<c2){
				cout<<-1;
				return 0;
			}else{
				for(int i=1;i<n;i++){
					if(s[i]=='1'&&s[i-1]=='1'){
						ans++;
					}
				}
			}
		}
		cout<<ans;
	}else if(t=="10"){
		int flag=0,p=0,ans=0;
		for(int i=0;i<n;i++){
			if(s[i]=='1'){
				p=i;
				break;
			}
		}
		for(int i=p;i<n;i++){
			if(s[i]=='1'){
				if(flag==0){
					flag=1;
				}
			}else{
				if(flag){
					flag=0;
					ans++;
				}
			}
		}
		cout<<ans;
	}else if(t=="01"){
		int flag=0,p=0,ans=0;
		for(int i=0;i<n;i++){
			if(s[i]=='0'){
				p=i;
				break;
			}
		}
		for(int i=p;i<n;i++){
			if(s[i]=='0'){
				if(flag==0){
					flag=1;
				}
			}else{
				if(flag){
					flag=0;
					ans++;
				}
			}
		}
		cout<<ans;
	}else if(t=="000"||t=="111"){
		int c1=0,c2=0;
		for(int i=0;i<n;i++){
			if(s[i]=='0') c1++;
			else c2++;
		}
		if(t=="000"){
			if((c2+1)*2<c1){
				cout<<-1;
				return 0;
			}
		}else{
			if((c1+1)*2<c2){
				cout<<-1;
				return 0;
			}
		}
		vector<int> v;
		int cnt=0,ans=0,cnt0=0,cnt1=0;
		for(int i=0;i<n;i++){
			if(s[i]==t[0]){
				cnt++;
			}else{
				v.push_back(cnt);
				cnt=0;
			}
		}
		v.push_back(cnt);
		for(int i=0;i<v.size();i++){
			if(v[i]==0){
				cnt0++;
			}else if(v[i]==1){
				cnt1++;
			}
		}
		for(int i=0;i<v.size();i++){
			if(v[i]<=2) continue;
			int need=v[i]-2;
			int n0=need/2,n1=need%2;
			if(n0<=cnt0){
				ans+=n0;
				cnt0-=n0;
			}else{
				ans+=cnt0;
				int l=n0-cnt0;
				cnt0=0;
				n1+=l*2;
			}
			ans+=n1;
			cnt1-=n1;
		}
		cout<<ans;
	}else if(t[0]!=t[2]){
		int ans=0;
		for(int i=1;i<n-1;i++){
			if(s[i]==t[1]&&s[i-1]==t[0]&&s[i+1]==t[2]){
				ans++;
			}
		}
		cout<<ans;
	}else if(t=="010"){
		int ans=0;
		for(int i=1;i<n-1;i++){
			if(s[i]=='1'&&s[i-1]=='0'&&s[i+1]=='0'){
				ans++;
			}
		}
		cout<<(ans+1)/2;
	}else if(t=="101"){
		int ans=0;
		for(int i=1;i<n-1;i++){
			if(s[i]=='0'&&s[i-1]=='1'&&s[i+1]=='1'){
				ans++;
			}
		}
		cout<<(ans+1)/2;
	}
	return 0;
}
```

~~大分类讨论还是太史了。~~
