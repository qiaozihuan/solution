场上由于某个贪心没仔细想，导致挂掉了。

首先，看到 $|T| \le 3$，就已经能够猜到这是一道大力分讨题。然后一共有 $14$ 种 $T$。

而这么多种中，又有几个是类似的，如 $101$ 与 $010$，只需要把 $0$ 看作 $1$，把 $1$ 看作 $0$ 即可。所以目前有 $7$ 种情况。

仔细观察后，我们又发现：$001$ 与 $011$ 也很类似。我们只需要先把 $011$ **翻转**过来得到 $110$，再让 $110$ 把 $0$ 换成 $1$，把 $1$ 换成 $0$，就可以得到 $001$ 了。

真正要讨论的，只有 $6$ 种情况，分别是 $0$，$00$，$01$，$000$，$001$，$010$。

::::info[判断无解]
首先如果能够操作任意次，能够变出什么花样来呢？

我们对于翻转并不熟悉，并且发现当翻转长度为 $2$ 时，这就等同于 `swap` 操作。

这又引导我们去往冒泡排序上想。

我们可以给 $S$ 的每个下标，都拟定一个权值，然后根据冒泡排序，以这个权值为关键字排序。那么就能够得到一种的 $01$ 顺序。

所以~其实只需要至多操作 $O(n^2)$ 次，就一定能得到你想要的排列顺序~，并且你因此能得到任意排列。

那么进行分讨即可。

- 对于 $T=0$，只要 $S$ 中包含 $0$，就是无解的。~显然你并不能让某个字符凭空消失。~
- 对于 $T=00$，只要 $S$ 中的 $1$ 不能把所有的 $0$ 给分开，就是无解的。那么最坏，但是能满足的方式大概长这样：
  
  :::align{center}
  $010101\cdots01010$
  :::
  
  即当 $cnt_0 \ge cnt_1+2$ 时无解。
- 对于 $T=000$，与 $T=00$ 类似，贪心地把每两个 $2$ 中用一个 $1$ 隔开。长这样：

  :::align{center}
  $001001001\cdots00100100$
  :::

  即当 $\lceil cnt_0/2 \rceil \ge cnt_1+2$ 时无解。
- 而对于其他几种情况，我们都可以让序列变成
  :::align{center}
  $000000\cdots111111$

  或
  
  $111111\cdots000000$
  :::
  
  就能轻易地让序列合法。
::::

后文只讨论合法情况。
::::info[$T=0$]
这种情况是最简单的，因为合法，所以满足所有字符都为 $0$，不需要操作，答案为 $0$。
::::

::::info[$T=00$]
众所周知，一个 $01$ 串是可以看作 $0$ 块和 $1$ 块交错得到的。所以如果有一段 $0$ 串，且长度 $\ge 2$，长度为 $len$，那么就需要把它断成一个一个的。这时候答案就应该加上 $len-2$。

$O(n)$ 从左往右扫一遍即可。
::::

::::info[$T=01$]
统计 $01$ 子串在 $S$ 中出现几次即可，因为 $01$ 只需要花 $1$ 次分开。
::::

::::info[$T=000$]
这个应该是最难的。

我的场上想法是：只需要在一堆 $0$ 中间插入 $1$ 即可，然后统计需要多少个 $1$ 才能把这一堆 $0$ 分成长度 $\le 2$ 的小段。

然而，这个显然是错误的。

正确的做法是然那些长度 $>2$ 的 $0$ 串匀一些给那些长度 $<2$ 的 $0$ 串。

那么这个也只需要分别统计长度为 $0$，$1$ 的 $0$ 串数量及需要匀多少。 
::::

::::info[$T=001$]
统计字符串 $001$ 在 $S$ 中出现次数即可。
::::

::::info[$T=010$]
统计字符串 $010$ 在 $S$ 中出现次数即可。然后我们可以只用一次操作，让两个 $010$ 消失。所以答案为 $cnt/2+(cnt \bmod 2)$。
::::

说了这么多了，有些难消化？看看代码就好啦。
::::info[code]
```
#include<bits/stdc++.h>
#define int long long
#define pb push_back
#define eb emplace_back
#define is insert
#define es erase
#define fir first
#define sec second
#define pii pair<int,int>
using namespace std;
int n,m,cnt[2],g1,g2,ans;
string s,t;
vector<pii>rec[2];
inline int calc(int cnt){
	if(cnt<=2)return 0;
	int res=0;
	if(cnt%2){
		if(g2){
			res++;
			g2--;
			cnt--;
		}
		else{
			g2++;
			cnt++;
		}
	}
	while(g1){
		if(cnt<=2)break;
		res++;
		g1--;
		cnt-=2;
	}
	while(g2){
		if(cnt<=2)break;
		res++;
		g2--;
		cnt--;
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>s>>t;
	n=s.size(),m=t.size();
	if(t[0]=='1'){
		for(int i=0;i<m;i++){
			if(t[i]=='1'){
				t[i]='0';
			}
			else{
				t[i]='1';
			}
		}
		for(int i=0;i<n;i++){
			if(s[i]=='1'){
				s[i]='0';
			}
			else{
				s[i]='1';
			}
		}
	} 
	for(int i=0;i<n;i++){
		cnt[0]+=(s[i]=='0');
		cnt[1]+=(s[i]=='1');
		if(!i){
			if(s[i]=='0'){
				rec[0].eb(i,i);
			}
			else{
				rec[1].eb(i,i);
			}
		}
		else{
			if(s[i]=='0'){
				if(rec[0].size()&&rec[0].back().sec==i-1){
					rec[0].back().sec=i;
				}
				else{
					rec[0].eb(i,i);
				}
			}
			else{
				if(rec[1].size()&&rec[1].back().sec==i-1){
					rec[1].back().sec=i;
				}
				else{
					rec[1].eb(i,i);
				}
			}
		}
	}
	if(t=="0"){
		if(cnt[0]){
			cout<<-1;
		}
		else{
			cout<<0;
		}
	}
	if(t=="00"){
		if(cnt[0]>cnt[1]+1){
			cout<<-1;
		}
		else{
			for(int i=0;i<n;){
				int cnt=0;
				while(1){
					if(s[i]=='0'){
						cnt++;
						i++;
						continue;
					}
					else{
						break;
					}
				}
				i++;
				if(cnt>=2){
					ans+=cnt-1;
				}
			}
			cout<<ans;
		}
	}
	if(t=="01"){
		ans=rec[1].size();
		if(rec[1].size()){
			if(rec[1][0].fir==0){
				ans--;
			}
		}
		cout<<ans;
	}
	if(t=="000"){
		if(cnt[0]/2+(cnt[0]%2)>cnt[1]+1){
			cout<<-1;
		}
		else{
			if(s[0]=='0'){
				if(s[1]=='1')g2++;
			}
			if(s[0]=='1'){
				g1++;
			}
			if(s[0]=='1'&&s[1]=='1'){
				g1++;
			}
			for(int i=1;i<n-1;i++){
				if(s[i]=='1'&&s[i+1]=='1'){
					g1++;
				}
				if(s[i]=='0'&&s[i+1]=='1'&&s[i-1]=='1'){
					g2++;
				}
			}
			if(s[n-1]=='1'){
				g1++;
			}
			if(s[n-1]=='0'&&s[n-2]=='1'){
				g2++;
			}
			s.push_back('1');
			for(int i=0;i<=n;){
				int cnt=0;
				while(i<=n){
					if(s[i]=='0'){
						cnt++;
						i++;
						continue;
					}
					else{
						break;
					}
				}
				i++;
				ans+=calc(cnt);
			}
			cout<<ans;
		}
	}
	if(t=="001"){
		bool fl=0;
		int cnt=0,la=-1;
		for(int i=0;i<n;i++){
			if(s[i]=='1'){
				if(i==1||i==0){
					fl=1;
				}
				if(la==-1){
					cnt++;
				}
				la=i; 
			} 
			else{
				if(i-la>=2){
					la=-1;
				}
			}
		}
		ans=cnt-fl;
		cout<<ans;
	} 
	if(t=="010"){
		int cnt=0;
		for(int i=1;i<n-1;i++){
			if(s[i]=='1'){
				if(s[i-1]=='0'&&s[i+1]=='0'){
					cnt++;
				}
			}
		}
		ans=cnt/2+(cnt%2);
		cout<<ans;
	}
	if(t=="011"){
		for(int i=0;i<m;i++){
			if(t[i]=='1'){
				t[i]='0';
			}
			else{
				t[i]='1';
			}
		}
		for(int i=0;i<n;i++){
			if(s[i]=='1'){
				s[i]='0';
			}
			else{
				s[i]='1';
			}
		}
		reverse(s.begin(),s.end());
		reverse(t.begin(),t.end());
		bool fl=0;
		int cnt=0,la=-1;
		for(int i=0;i<n;i++){
			if(s[i]=='1'){
				if(i==1||i==0){
					fl=1;
				}
				if(la==-1){
					cnt++;
				}
				la=i; 
			} 
			else{
				if(i-la>=2){
					la=-1;
				}
			}
		}
		ans=cnt-fl;
		cout<<ans;
	}
}
```
::::

写的比较冗余（大部分是考场写的），见谅。
