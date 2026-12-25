## 背景

- **UPD 20231009**：本来 2021 年 8 月 2 日就找到了更高效稳定的优化方法，一直留着坑，所以重构了一下。
- [原题解](https://www.luogu.com.cn/paste/9flkzluq)

观察 hash 好题。

## 简述

给定二进制字典 $S_n$ 和 $m$ 个二进制询问串（长度均为 $256$），询问对于每个询问串， $S$ 中是否存在 $S_i$，使得 $S_i$ 与询问串不同的字符不超过 $k_i$。

$1 \le n \le 4 \times {10}^5$，$1 \le m \le 1.2 \times {10}^5$，$0 \le k_i \le 15$。

## 解法

首先注意到数据范围里 $k_i\le 15$，这启示我们往奇怪的地方想。

考虑把 $S$ 和询问串都分为 $16$ 段。

先预处理一遍 $S$，将 $16\cdot n$ 段转换成十进制扔进 hash 表里，同时记录每一段所在的字符串编号。

然后对于每个询问串，分成 $16$ 个数分别在对应的 hash 表里找相同的数。找到了就用 $in$ 存储该数所在字符串的下标。接下来遍历 $s_{in}$，找不同的字符数并统计，判断 $cnt$ 有没有超过 $k$。

根据抽屉原理，上述方法复杂度正确。

## 代码

### 优化

我们可以考虑预处理出字典串中分为的 $16\cdot n$ 段全部进行预处理；选用 `__builtin_popcount()` 函数；加入剪枝等方式提高代码效率。

### 函数

- `Tr_rea` 把 16 进制串变成 2 进制
- `Tr_sol` 处理强制在线
- `Tr_num` 把二进制分成 $16$ 段转换成 int
- `Dif_bet` 判断 $a,b$ 之间不同的位数

### 代码

```cpp
#include <cstdio>

#define ull unsigned long long
#define N 400000
#define T 65536
using namespace std;
inline int rd(){
	char c;
	bool flag = 0;
	while((c = getchar()) < '0' || c > '9')
	    if(c == '-') flag = 1;
	int res = c - '0';
	while((c = getchar()) >= '0' && c <= '9')
	    res = (res << 3) + (res << 1) + c - '0';
	return flag ? -res : res;
}
bool r[300], s[N + 1][300];
inline int Pre(char c){
	if(c >= '0' && c <= '9') return c - '0';
	else return 10 + c - 'A';
}
inline int Tr_sol(int op, int x){
	if(!op) return x;
	return 15 - x;
}
inline int Tr_num(bool r[], int l){
	int ans = 0;
	int base = 1;
	for(int i = l + 15 ; i >= l ; i--){
		ans += base * r[i];
		base *= 2;
	}
	return ans;
}
ull myRand(ull &k1, ull &k2){
    ull k3 = k1, k4 = k2;
    k1 = k4;
    k3 ^= (k3 << 23);
    k2 = k3 ^ k4 ^ (k3 >> 17) ^ (k4 >> 26);
    return k2 + k4;
}
void gen(int n, ull a1, ull a2){
    for(int i = 1 ; i <= n ; i++)
        for(int j = 0 ; j < 256 ; j++)
            s[i][j] = (myRand(a1, a2) & (1ull << 32)) ? 1 : 0;
}
char c[300];
ull a1, a2;
int n, m, k, ans = 0, in;
int len[20][T];
int h[20][T][20];
int tr[16], y[64];
inline void Sol(){
	scanf("%s", c);
	for(int i = 0 ; i < 64 ; i++)
		y[i] = Tr_sol(ans, Pre(c[i]));
	for(int i = 0 ; i < 64 ; i += 4){
		tr[i / 4] = y[i + 3];
		tr[i / 4] += y[i] * 4096 + y[i + 1] * 256 + y[i + 2] * 16; 
	}
	k = rd();
	for(int i = 0 ; i < 16 ; i++){
		int x = tr[i];
		int nu = i;
		int siz = len[nu][x];
		if(siz == 0) continue;
		for(int j = 0 ; j < siz ; j++){
			in = h[nu][x][j];
			int cnt = 0;
			for(int o = 0 ; o < 256 ; o += 16){
			    int y = Tr_num(s[in], o);
			    int z = tr[o / 16];
				cnt += __builtin_popcount(z ^ y);
				if(cnt > k) break;
			}
			if(cnt <= k){
			    ans = 1;
				puts("1");
				return;
			}
		}
	}
	ans = 0;
	puts("0");
}
int main(){
	// freopen("qi.in" , "r", stdin );
	// freopen("qi.out", "w", stdout);
	n = rd(), m = rd();
	scanf("%llu%llu", &a1, &a2);
	gen(n, a1, a2);
	for(int i = 1 ; i <= n ; i++){
		for(int j = 0 ; j < 16 ; j++){
			int x = Tr_num(s[i], j * 16);
			h[j][x][len[j][x]++] = i;
		}
	}
	while(m--)
		Sol();
	return 0;
}
```

共计 101 行，码量 2.18 KB。足够通过此题。
