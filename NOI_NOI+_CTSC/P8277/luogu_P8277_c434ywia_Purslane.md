# Solution

基础的贪心：对于每个位置，我们希望它尽量往后匹配。

显然这是错的。比如一个位置的值如果是 $n$，如果能匹配到一个比较靠后的长度，但是下一个字符是 `U` 那么肯定是不可能的。

所以又有了一个朴素的想法——对于每个位置，记录使得下一个位置是 `U` 和 `D` 的最长位置。只在这些有用的位置间转移即可做到 $O(n \log n)$。

考场就这么写吧，能过：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10;
int n,p[MAXN],ans,bt[3][MAXN];
string S;
void update(int pos,int op,int v) {
	if(op==2) pos=n-pos+1;
	while(pos<=n) bt[op][pos]=max(bt[op][pos],v),pos+=pos&-pos;
	return ;
}
int query(int pos,int op) {
	int ans=0;
	if(op==2) pos=n-pos+1;
	while(pos) ans=max(ans,bt[op][pos]),pos-=pos&-pos;
	return ans;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>p[i];
	cin>>S,S="&"+S;
	map<char,int> t;
	t['U']=1,t['D']=2;
	ffor(i,1,n) {
		ans=max(ans,0);
		int p1=query(p[i],1);
		int p2=query(p[i],2);
		if(p1) ans=max(ans,p1),p1++;
		if(p2) ans=max(ans,p2),p2++;
		if(p1<n) update(p[i],t[S[p1]],p1);
		if(p2<n) update(p[i],t[S[p2]],p2);	
		update(p[i],t[S[1]],1);
	}
	cout<<ans;
	return 0;
}
```

我们只需要证明：最优解都可以被这样选出来。

取最后一个数最靠前的最优解。设他的答案是 $k$。显然它有一个前驱答案是 $k-1$，且这个 $k-1$ 是满足下一个位置为 `U` 或 `D` 的最大值。

考虑这个前驱的前驱。如果这个新的前驱答案为 $\le k-2$ 即证。否则，新前驱的答案为 $k-1$。（设最后一个数是 $lst$，前驱是 $p$，前驱的前驱是 $pp$）我们担心这时 $p$ 就不能通过 $pp$ 转移而来。

这种情况只会发生在 $a_{pp} > a_{lst} > a_p$ 或者恰好相反的情况下（否则，能从 $lst$ 直接跳到 $pp$ 而且答案不变）。我们就考虑这种情况吧。

显然第 $k$ 位要求的是 `U`。我们需要从 $k-1$ 位转移到 $p$，这一位要求是 `D`。

这两位恰好不一样，所以对于 $lst$ 来说恰好会把他们当成关键点找出来。

即证。
