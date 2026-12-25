## 解题思路：
首先我们看完题面后最优策略一定是将出去的人以楼层从大到小放进去。那么考虑如果有一个人 $x$ 的后面有比他要去的楼层小的人 $y$，那么 $x$ 出去时一定不会让别人暂时出去，因为 $y$ 就会将 $y$ 以前还没走的人层数变成从小到大。  
所以一个人 $x$ 出去时会让别人暂时出去仅当 $a_{x}$ 是后缀最小值，同时 $x$ 出去时会将在他前面还没走的人暂时出去，没走的人 $y$ 自然就是 $a_{x} < a_{y}$ 的人了。  
**所以答案变成了：人数加每个后缀最小值前面有多少比它大的数**。  
由于是后缀最小值前面比它大的数，又由于后缀最小值的后面的数都比他大，所以每个后缀最小值前面有多少比它大的数 $=$ 比它大的数减去它后面有多少数。  
我们发现删除不好弄，于是离线下来，变成了加数。  
加数后，贡献变成了两类，分别是别人对他的贡献和他对别人的贡献。  
1. 当加入的这个数是后缀最小值时，我们就先把他的答案加上，然后再考虑它可能还会删掉其他后缀最小值，例如在 `2` 后面插入个 `1`，就会将 `2` 的后缀最小值删掉，同时再把这些删掉的后缀最小值的答案减去。由于他是后缀最小值，所以后面的数一定全部大于它，没有他对别人的贡献。  
2. 当这个数不是后缀最小值时，没有人会对他有贡献，所以只会有他对别人有贡献，即在他后面比他小的后缀最小值的个数，这又是一个二维问题了，不过我们可以发现，这个数前面的后缀最小值一定都比他小，所以就等于它后面的后缀最小值个数减去后缀最小值比他大的个数。  
$O(n \log n)$。  
## CODE：
```cpp
#include <bits/stdc++.h>
using namespace std;
inline int read(){
	int x = 0, f = 1;
	char op = getchar();
	while(op < '0' || op > '9'){
		if(op == '-') f = -1;
		op = getchar();
	}
	while(op >= '0' && op <= '9'){
		x = x * 10 + (op - '0');
		op = getchar();
	}
	return x * f;
}
int n, q, a[100005], pos[100005], t[100005];
int Ca[100005], Cb[100005], Cc[100005], Cd[100005], Ce[100005];
long long ans[100005];
set<int> s;//后缀最小值集合 
//Ca[i] 存的是1~i的没被删的个数
//Cb[i] 存的是数值i~n中，所对应的位置没被删的数
//Cc[i] 存的是i~n中的后缀最小值。
//Cd[i] 存的是后缀最小值的权值在i~n的个数
//Ce[i] 存的是的位置在i~n的个数 

void Add(int x, int c){
	for(int i = x; i <= n; i += (i & (-i))) Ca[i] += c;
}
void aDd(int x, int c){
	for(int i = x; i; i -= (i & (-i))) Cb[i] += c;
}
void adD(int x, int c){
	for(int i = x; i; i -= (i & (-i))) Cc[i] = min(Cc[i], c);
}
void ADD(int x, int c){
	for(int i = x; i; i -= (i & (-i))) Cd[i] += c;
}
void ADd(int x, int c){
	for(int i = x; i; i -= (i & (-i))) Ce[i] += c;
}
int Ask(int x){
	int res = 0;
	for(int i = x; i; i -= (i & (-i))) res += Ca[i];
	return res;
}
int aSk(int x){
	int res = 0;
	for(int i = x; i <= n; i += (i & (-i))) res += Cb[i];
	return res;
}
int asK(int x){
	int res = n + 1;
	for(int i = x; i <= n; i += (i & (-i))) res = min(res, Cc[i]);
	return res;
}

int ASK(int x){
	int res = 0;
	for(int i = x; i <= n; i += (i &(-i))) res += Cd[i];
	return res;
}
int ASk(int x){
	int res = 0;
	for(int i = x; i <= n; i += (i & (-i))) res += Ce[i];
	return res;
}
int Suan(int x){
	return aSk(a[x] + 1) - (Ask(n) - Ask(x));
}
int main(){
	n = read(); q = read();
	for(int i = 1; i <= n; i++) a[i] = read(), t[i] = q + 1;
	memset(Cc, 0x3f, sizeof(Cc));
	for(int i = 1; i <= q; i++) t[pos[i] = read()] = i;
	for(int i = 1; i <= n; i++) if(t[i] == q + 1) Add(i, 1), aDd(a[i], 1), adD(i, a[i]); //总是没被删得数 
	for(int i = 1; i <= n; i++){
		if(t[i] == q + 1 && asK(i) == a[i]){
			ans[q] += Suan(i);
			s.insert(i);
			ADD(a[i], 1); //更新 
			ADd(i, 1);
		}
		if(t[i] == q + 1)ans[q]++;
	}
	for(int i = q - 1; i>= 0; i--){
		ans[i] = ans[i + 1] + 1; //比前面的加了一个人 
		if(asK(pos[i + 1]) >= a[pos[i + 1]]){ //后缀最小值 
			ans[i] += Suan(pos[i + 1]);
			auto it = s.lower_bound(pos[i + 1]);
			if(it != s.begin()){
				it--; //找到pos[i+1]前的后缀最小值 
				while(it != s.begin() && a[(*(it))] > a[pos[i + 1]]){
					auto p = it;
					p--;
					ADD(a[(*(it))], -1);//更新 
					ADd((*(it)), -1);
					ans[i] = ans[i] - Suan((*(it)));
					s.erase(it);
					it = p;
				}
				if(a[(*(it))] > a[pos[i + 1]]) {//可能前面的都被删了 
					ADD(a[(*(it))], -1);
					ADd((*(it)), -1);
					ans[i] = ans[i] - Suan((*(it)));
					s.erase(it);
				}
			}
			s.insert(pos[i + 1]); //加入 
			ADD(a[pos[i + 1]], 1);
			ADd(pos[i + 1], 1);
		} else {
			ans[i] += ASk(pos[i + 1]) - ASK(a[pos[i + 1]]); //计算 
		}
		Add(pos[i + 1], 1), aDd(a[pos[i + 1]], 1), adD(pos[i + 1], a[pos[i + 1]]); //加入 
	}
	for(int i = 0; i<= q; i++) printf("%lld ", ans[i]);
	 return 0;
}
```
