这里因该是一个更加好理解的简单，没有繁琐证明的简单做法。

首先，感觉出现奇数次太抽象了，于是我们令所有 $x\bmod2=1,y\bmod2=1$ 的点的染色全部都换一下。发现题目条件变为了出现偶数次。这样做的好处是现在整个矩阵中任意四个位置可以构成矩形的位置的染色都会满足题目限制。个人感觉会稍微好看不少。

然后你手玩一下发现（或者是经典套路），只要确定第一行和第一列就可以确定整个矩阵。首先可以判定初始答案为  $2^{n+m-1}$。然后注意到每一步你填的那一行或者那一列已经有填过数了，相当于确定了那一行和当前行（那一列和当前列）的元素关系，答案除以二。

于是用拓展域并查集随便维护一下就可以了。


```cpp
// Problem: P3631 [APIO2011] 方格染色
// URL: https://www.luogu.com.cn/problem/P3631
// Writer: WRuperD
// Powered by CP Editor (https://cpeditor.org)

#include<bits/stdc++.h>
using namespace std;
const long long inf = 1e18;
const int mininf = 1e9 + 7;
#define int long long
#define pb emplace_back
inline int read(){int x=0,f=1;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return x*f;}
inline void write(int x){if(x<0){x=~(x-1);putchar('-');}if(x>9)write(x/10);putchar(x%10+'0');}
#define put() putchar(' ')
#define endl puts("")
const int MAX = 3e5 + 10;
const int mod = 1e9;
int quickPower(int a,int b,int p){int base=a,ans=1;while(b){if(b&1)ans*=base,ans%=p;base*=base;base%=p;b>>=1;}return ans;}

map <pair<int,int>, int> a;
int st[MAX], st2[MAX];
int fa[MAX * 4];
int find(int x){
	if(fa[x] == x)	return x;
	return fa[x] = find(fa[x]);
}

void merge(int x, int y){
	fa[find(x)] = find(y);
}

void solve(){
	// int inv = quickPower(2, mod - 2, mod);
	int n = read(), m = read(), q = read();
	int ans = n + m - 1;
	for(int i = 1; i <= 2 * n + 2 * m + 1; i++)	fa[i] = i;	
	for(int i = 1; i <= max(n, m); i++)	st[i] = st2[i] = -1;
	while(q--){
		int x = read(), y = read(), val = read();
		if(x % 2 and y % 2)	val ^= 1;
		a[make_pair(x, y)] = val;
		bool fl = 0;
		bool fl2 = 1;
		for(int i = 1; i <= n; i++){
			if(st[y] == -1)	break;
			i = st[y];
			// if(a.count(make_pair(i, y))){
			fl2 = 0;
			if((a[make_pair(i, y)] ) == val){
				if(find(i + n) == find(x) or find(x + n) == find(i)){
					puts("0"), exit(0);
					break;
				}
				if(find(i + n) == find(x + n) or find(i) == find(x))	break;
				fl = 1;
				merge(i + n, x + n), merge(i, x);
			}else{
				if(find(i + n) == find(x + n) or find(i) == find(x)){
					puts("0"), exit(0);
					break;
				}
				if(find(i + n) == find(x) or find(x + n) == find(i))	break;
				fl = 1;
				merge(i + n, x), merge(i, x + n);
			}
			break;
		}
		
		for(int i = 1; i <= m; i++){
			if(st2[x] == -1){
				break;
			}
			i = st2[x];
			fl2 = 0;
			if((a[make_pair(x, i)]) == val){
				if(find(2 * n + i + m) == find(2 * n + y) or find(2 * n + y + m) == find(2 * n + i)){
					puts("0"), exit(0);
					break;
				}
				if(find(2 * n + i + m) == find(2 * n + y + m) or find(2 * n + i) == find(2 * n + y))	break;
				fl = 1;
				merge(2 * n + i + m, 2 * n + y + m), merge(2 * n + i, 2 * n + y);
			}else{
				if(find(2 * n + i + m) == find(2 * n + y + m) or find(2 * n + i) == find(2 * n + y)){
					// write(find(2 * n + i + m)), put(), write(find(2 * n + x + m)), endl;
					puts("0"), exit(0);
					break;
				}
				if(find(2 * n + i + m) == find(2 * n + y) or find(2 * n + y + m) == find(2 * n + i))	break;
				fl = 1;
				merge(2 * n + i + m, 2 * n + y), merge(2 * n + i, 2 * n + y + m);
			}
			break;
		}
		st2[x] = y;
		st[y] = x;
		if(fl or fl2)	ans --;
	}
	if(ans < 0)	puts("0");
	else write(quickPower(2, ans, mod)), endl;
}

signed main(){
	int t = 1;
	while(t--)	solve();
	return 0;
}
```
