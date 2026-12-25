首先对于每个位置，求出其前缀的 $B$、$C$、$S$ 的出现次数的差，分别记为 $a,b,c$，并将其视为一个三元组 $(a,b,c)$。此时很容易得到一个区间 $[l,r]$ 满足条件，当且仅当 $l$ 和 $r$ 的三元组，对应位置元素都不相同。

然后就化为了一个三位偏序问题，且连接符号是不等号。考虑对第一维排序，用树状数组维护第二位。考虑如何维护第三维。由于这题只需要维护不等号，所以我们在树状数组里面维护出最大值和次大值，并且强行要求取到次大值时第三维的值不能等于取到最大值时的。

```cpp
#include <cstdio>
#include <cstring>
#include <iostream>
#include <algorithm>
using namespace std;

const int N = 2000005;
struct node{int x, y, z, id;}; node p[N];
int n, ca, cb, cc, ans;

namespace BIT{
	int lowmin1[N], lowmin2[N], lowmax1[N], lowmax2[N], upmin1[N], upmin2[N], upmax1[N], upmax2[N];
	int lowbit(int x){return x & (- x);}
	void update(int x){
		int y = p[x].y, z = p[x].z, id = p[x].id;
		for(int i = y; i <= 2 * n + 1; i += lowbit(i)){
			if(id > p[lowmax1[i]].id){
				if(z != p[lowmax1[i]].z) lowmax2[i] = lowmax1[i];
				lowmax1[i] = x;
			}else if(z != p[lowmax1[i]].z && id > p[lowmax2[i]].id) lowmax2[i] = x;
			if(id < p[lowmin1[i]].id){
				if(z != p[lowmin1[i]].z) lowmin2[i] = lowmin1[i];
				lowmin1[i] = x;
			}else if(z != p[lowmin1[i]].z && id < p[lowmin2[i]].id) lowmin2[i] = x;
		}
		for(int i = y; i; i -= lowbit(i)){
			if(id > p[upmax1[i]].id){
				if(z != p[upmax1[i]].z) upmax2[i] = upmax1[i];
				upmax1[i] = x;
			}else if(z != p[upmax1[i]].z && id > p[upmax2[i]].id) upmax2[i] = x;
			if(id < p[upmin1[i]].id){
				if(z != p[upmin1[i]].z) upmin2[i] = upmin1[i];
				upmin1[i] = x;
			}else if(z != p[upmin1[i]].z && id < p[upmin2[i]].id) upmin2[i] = x;
		}
	}
	void query(int x){
		int y = p[x].y, z = p[x].z, id = p[x].id;
		for(int i = y - 1; i; i -= lowbit(i)){
			if(p[lowmax1[i]].z == z) ans = max(ans, p[lowmax2[i]].id - id);
			else ans = max(ans, p[lowmax1[i]].id - id);
			if(p[lowmin1[i]].z == z) ans = max(ans, id - p[lowmin2[i]].id);
			else ans = max(ans, id - p[lowmin1[i]].id);
		}
		for(int i = y + 1; i <= 2 * n + 1; i += lowbit(i)){
			if(p[upmax1[i]].z == z) ans = max(ans, p[upmax2[i]].id - id);
			else ans = max(ans, p[upmax1[i]].id - id);
			if(p[upmin1[i]].z == z) ans = max(ans, id - p[upmin2[i]].id);
			else ans = max(ans, id - p[upmin1[i]].id);
		}
	}
};
using namespace BIT;

bool cmp(node &r1, node &r2){return r1.x < r2.x;}
bool cmp2(node &r1, node &r2){return r1.x > r2.x;}
int main(){
	scanf("%d", &n); int tmp; char lst = '&';
	for(int i = 1; i <= n; i ++){
		char c; cin >> c; ca += (c == 'B'); cb += (c == 'C'); cc += (c == 'S');
		p[i].x = cb - ca; p[i].y = cc - cb + n + 1; p[i].z = cc - ca; p[i].id = i;
		if(c == lst) tmp ++; else tmp = 1; lst = c; ans = max(ans, tmp);
	}
	if(ca != cb && cb != cc && cc != ca){printf("%d\n", n); return 0;}
	sort(p + 1, p + n + 1, cmp); p[n + 1].id = - 1; p[n + 2].id = n + 2;
	for(int i = 1; i <= 2 * n + 1; i ++) lowmin1[i] = lowmin2[i] = upmin1[i] = upmin2[i] = n + 2;
	for(int i = 1; i <= 2 * n + 1; i ++) lowmax1[i] = lowmax2[i] = upmax1[i] = upmax2[i] = n + 1;
	for(int j, i = 1; i <= n; i = j + 1){
		for(j = i, query(j); j < n && p[j + 1].x == p[j].x; query(++ j));
		for(j = i, update(j); j < n && p[j + 1].x == p[j].x; update(++ j));
	}
	sort(p + 1, p + n + 1, cmp2); p[n + 1].id = -1, p[n + 2].id = n + 2;
	for(int i = 1; i <= 2 * n + 1; i ++) lowmin1[i] = lowmin2[i] = upmin1[i] = upmin2[i] = n + 2;
	for(int i = 1; i <= 2 * n + 1; i ++) lowmax1[i] = lowmax2[i] = upmax1[i] = upmax2[i] = n + 1;
	for(int j, i = 1; i <= n; i = j + 1){
		for(j = i, query(j); j < n && p[j + 1].x == p[j].x; query(++ j));
		for(j = i, update(j); j < n && p[j + 1].x == p[j].x; update(++ j));
	}
	printf("%d\n", ans); return 0;
}
```
