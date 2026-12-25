这是一道充分发扬人类智慧的题目。

### 思路

因为题目求的是~~哈密瓜~~曼哈顿距离，所以前 $k$ 小它的 $x$ 和 $y$ 差距必然比较小，所以我们可以按照 $x$ 排序，然后贪心寻找每个点与当前点往后 $2000$ 个点的点的距离，存入 `multiset` 中，最后输出。

然后就过了，但是为了防止被 hack，可以再按照 $y$ 排序，将答案合并。

### Code

```cpp
#include<bits/stdc++.h>
#define uint unsigned int
#define N 250005
using namespace std;
struct node{
	int x,y;
} dat[N];
int n,k;
multiset<uint> s;
bool cmp(node a,node b){
	if(a.x == b.x){
		return a.y < b.y;
	}
	return a.x < b.x;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n >> k;
	for(int i = 1;i <= n;i ++){
		cin >> dat[i].x >> dat[i].y;
	}
	sort(dat + 1,dat + n + 1,cmp);
	for(int i = 1;i <= n;i ++){
		for(int j = i + 1;j <= min(i + 2000,n);j ++){
			uint dist = (uint)(abs(dat[i].x - dat[j].x)) + (uint)(abs(dat[i].y - dat[j].y));
			if(s.size() < k){
				s.insert(dist);
			}else if(*s.rbegin() > dist){
				s.erase(--s.end());
				s.insert(dist);
			}
		}
	}
	for(uint i : s){
		cout << i << "\n";
	}
	return 0;
}
```
