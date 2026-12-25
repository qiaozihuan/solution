很有意思的题目。

先考虑如果只有四位的话怎么去做，显然我们可以通过询问 $1000$ 来做到控制答案的奇偶性，不妨让结果（指目前 $1$ 的个数）为偶数，显然如果结果为 $0$ 或 $4$ 就已经做完了。

如果结果是 $2$ 的话，显然只有两种可能的情况，一种是两个 $1$ 是相邻的，例如 $1100$，要么就是两个 $1$ 分开，如 $1010$。

我们可以通过询问 $1010$ 来使第二种情况的结果变为 $0$ 或 $4$，同时如果目前是第一种情况，也不会改变什么。

而如果是第一种情况的话，询问 $1100$ 即可将其变为 $0$ 或 $4$ 或第二种情况，再问一遍 $1010$ 就做完了。 

回到原题，同样的，我们先将结果变为偶数。这个时候我们需要发现一个串 $10101010$。这个串的优势在于它只有两种变化的可能，信息量是很大的。不难发现再询问一个 $10101010$ 后即可算出目前的奇数位和偶数位各有几个 $1$。注意此时我们无法区分奇数位和偶数位。

我们肯定要去尽量使得奇数位和偶数位都分开用四位的方法去做。所以如果奇数位有奇数个 $1$（注意此时偶数位一定也有奇数个 $1$），直接询问 $11000000$ 即可使得奇数位和偶数位都有偶数个 $1$。

那么，类似地，比如对于奇数位来说，只有三种情况，全 $0$ 或全 $1$（这是同一种），两个 $1$ 相邻，两个 $1$ 分开。且询问 $10101010$ 的时候并不会改变情况。

如果奇数位和偶数位都是第一种情况，就做完了，非常容易将结果变成 $0$。

下文中，如果出现上一种情况，立刻终止判断。$(1)$ 代表第一种情况，$(2),(3)$ 同理。

首先，列举一下目前所有的情况：（奇偶位不区分）

$(1)+(2),(1)+(3),(2)+(2),(2)+(3),(3)+(3)$。

我们现在可以直接判断目前是哪种情况。

相当于一张图有六个点（还有一个是汇点），你也可以把汇点理解成 $(1)+(1)$，然后每个点有若干个策略，你需要给每个点定一个策略，每个策略是指向若干个点，最后你要让这张图变成一个 DAG，且每个点能到达终点。考虑倒着拓扑排序，即将目前状态归约到若干个已知可以到达汇点的点。（这段比较抽象）

如果目前是 $(3)+(3)$，则显然可以通过一步 $11001100$ 来完成。

如果目前是 $(1)+(3)$，我们问一步 $10001000$，可以归约到 $(3)+(3)$ 或者汇点 $(1)+(1)$。

如果目前是 $(2)+(2)$，我们参考之前四位的方法，问一步 $11110000$，可以归约到 $(1)+(1),(1)+(3),(3)+(3)$。

如果目前是 $(1)+(2)$，问一步 $10100000$，可以归约到 $(1)+(1),(1)+(3),(2)+(2)$。

如果目前是 $(2)+(3)$，现在只要没有自环就行，问一步 $11001100$，归约到 $(1)+(2)$。

然后就做完了，实现可能和这个不太一样，但是本质相同。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int INF = 1e18 + 7;
const int MOD = 998244353;
int qpow(int a,int b){
	int res = 1;
	for( ; b; b >>= 1){
		if(b & 1) res = (res * a) % MOD;
		a = (a * a) % MOD;
	}
	return res;
}
char buf[1<<21],*p1,*p2;
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,1<<20,stdin),p1 == p2) ? 0 : *p1++)
template <typename T>
inline void read(T& x){
    x = 0;
    int f = 1;
    char ch = gc();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = gc();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + ch - '0';
        ch = gc();
    }
    x *= f;
}
int T;
int pre = 0;
int query(string s){
	cout<<s<<endl;
	int x;
	cin>>x;
	pre = x;
	return x;
}
typedef pair<int,int> pii;
pii ask(){
	string t = "01010101";
	int x = pre;
	int y = query(t);
	if(!y) return {-1,-1};
	int z = 2 + (y - x) / 2;
	return {z,y - z};
}
bool check(pii oo){
	if(oo.first == -1 && oo.second == -1) return 1;
	if(oo.first == 0 && oo.second == 0) return 1;
	else if(oo.first == 4 && oo.second == 4){
		query("11111111");
		return 1;
	}
	else if(oo.first == 4 && oo.second == 0){
		query("10101010");
		pii res = ask();
		return check(res);
	}
	else if(oo.first == 0 && oo.second == 4){
		query("10101010");
		pii res = ask();
		return check(res);
	}
	return 0;
}
signed main(){
	cin>>T;
	while(T--){
		query("10000000");
		if(!pre) continue;
		if(pre & 1LL){
			query("10000000");
			if(!pre) continue;
		}
		pii res = ask();
		if(res.first & 1LL){
			query("11000000");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
		if(res.first + res.second == 6 || res.first + res.second == 2){
			query("10001000");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
		if(res.first == 2 && res.second == 2){
			query("11001100");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
		if(res.first + res.second == 2 || res.first + res.second == 6){
			query("10100000");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
		if(res.first == 2 && res.second == 2){
			query("11110000");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
		if(res.first == 2 && res.second == 2){
			query("11001100");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
		if(res.first + res.second == 2 || res.first + res.second == 6){
			query("10001000");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
		if(res.first == 2 && res.second == 2){
			query("11001100");
			if(!pre) continue;
		}
		res = ask();
		if(check(res)) continue;
	}
	return 0;
}
```
