场后看的。搞笑诈骗题。

观察性质，因为直接判定必然规避不掉求解前缀后缀最值状物，这两个不能增量做，所以考虑构造状物。如果只涉及 0，1 或者只涉及 2，3 那么很容易构造出解，以 0，1 为例，如果是 0 就将前面集体 $+1$，最后一个设为 $1$，如果为 $1$ 就设为 $i$。从构造出发我们可以想到如果只有 0，1 答案是唯一的，归纳法即可证明。

称 0，1 为白点，而 2，3 为黑点。黑点白点内部顺序可以直接确定，那么从小到大插入，设 $f[i, j]$ 为白点插入了 $i$ 个，黑点插入了 $j$ 个，大小为 $(i + j + 1)$ 的点一定插入在第 $(i+1)$ 个白点处或者第 $(j + 1)$ 个白点处。是否合法的判定为插入前 $i$ 个白点和前 $j$ 个黑点后，是否有完全为空或者完全被填满的一段前缀或后缀，直接预处理即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 5000, Mod = 998244353;
bool st;
void upd(int &x, int y) {
	x = ((x + y >= Mod) ? (x + y - Mod) : (x + y));
}
int o[N + 10], n, val[N + 10];
struct node {
	int pos, val;
	bool operator < (const node &other) const {
		return val < other.val;
	}
};
vector <node> sa, sb;
int lpre[N + 3][N + 3], lsuf[N + 3][N + 3];
int al[N + 3][N + 3], ar[N + 3][N + 3], f[N + 3][N + 3];
bool flag[N + 10];
bool ed;
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 1; i <= n; i++) cin >> o[i];
	int tot = 0;
	for(int i = 1; i <= n; i++) {
		if(o[i] == 0) {
			for(int j = 0; j < i; j++)
				if(o[j] <= 1) val[j]++;
			val[i] = 1;
			++tot;
		} 
		else if(o[i] == 1) val[i] = ++tot;
	}
	tot = 0;
	for(int i = n; i >= 1; i--) {
		if(o[i] == 2) {
			for(int j = i + 1; j <= n; j++)
				if(o[j] > 1) val[j]++;
			val[i] = 1;
			++tot;
		}
		else if(o[i] == 3) val[i] = ++tot;
	}
	for(int i = 1; i <= n; i++)
		if(o[i] <= 1) sa.push_back((node){i, val[i]});
		else sb.push_back((node){i, val[i]});
	sort(sa.begin(), sa.end());
	sort(sb.begin(), sb.end());

	int j1 = 1, j2 = n;
	al[0][0] = n + 1, ar[0][0] = 1, lsuf[0][0] = n + 1;
	for(int j = 0; j < sb.size(); j++) {
		flag[sb[j].pos] = 1;
		al[0][j + 1] = min(al[0][j], sb[j].pos);
		ar[0][j + 1] = max(ar[0][j], sb[j].pos);
		while(j1 <= n && flag[j1]) j1++;
		while(j2 >= 1 && flag[j2]) j2--;
		lpre[0][j + 1] = j1 - 1, lsuf[0][j + 1] = j2 + 1;
	}
	for(int i = 0; i < sa.size(); i++) {
		for(int i = 1; i <= n; i++) flag[i] = 0;
		j1 = 1, j2 = n;
		al[i + 1][0] = n + 1, ar[i + 1][0] = 1;
		for(int j = 0; j <= i; j++) {
			flag[sa[j].pos] = 1;
			al[i + 1][0] = min(al[i + 1][0], sa[j].pos);
			ar[i + 1][0] = max(ar[i + 1][0], sa[j].pos);
			while(j1 <= n && flag[j1]) j1++;
			while(j2 >= 1 && flag[j2]) j2--;
			lpre[i + 1][0] = j1 - 1, lsuf[i + 1][0] = j2 + 1;
		}
		for(int j = 0; j < sb.size(); j++) {
			flag[sb[j].pos] = 1;
			al[i + 1][j + 1] = min(al[i + 1][j], sb[j].pos);
			ar[i + 1][j + 1] = max(ar[i + 1][j], sb[j].pos);
			while(j1 <= n && flag[j1]) j1++;
			while(j2 >= 1 && flag[j2]) j2--;
			lpre[i + 1][j + 1] = j1 - 1, lsuf[i + 1][j + 1] = j2 + 1;
		}
	}

	f[0][0] = 1;
	for(int i = 0; i <= sa.size(); i++) {
		for(int j = 0; j <= sb.size(); j++) {
			int pos;
			if(i < sa.size()) {
				pos = sa[i].pos;
				if(o[pos] == 0) {
					if(al[i][j] > pos)
						upd(f[i + 1][j], f[i][j]);
				} 
				else if(o[pos] == 1) {
					if(lpre[i][j] == pos - 1) 
						upd(f[i + 1][j], f[i][j]);
				}
			}
			if(j < sb.size()) {
				pos = sb[j].pos;
				if(o[pos] == 2) {
					if(ar[i][j] < pos)
						upd(f[i][j + 1], f[i][j]);
				}
				else if(o[pos] == 3) {
					if(lsuf[i][j] == pos + 1)
						upd(f[i][j + 1], f[i][j]);
				}
			}
		}
	}
	cout << f[sa.size()][sb.size()] << '\n';
	// cerr << (&ed - &st) / 1024.0 / 1024.0 << '\n';
}
```
