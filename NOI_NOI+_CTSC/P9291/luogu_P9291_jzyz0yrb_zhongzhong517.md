人类智慧题。

首先，我们考虑将每个点归位。在原序列上操作是困难的，当右端点爆掉的时候操作次数是 $\log$ 级别的，即使加随机扰动也过不了，所以我们考虑在逆排列上操作。

先解释一下，逆排列由是原排列 $1\sim n$ 每个点出现的位置组成的排列，显然将原序列操作成 $1,2,3,\dots,n$ 时，逆序列也一样。

我们再来手推一下这个操作在逆序列上会发生什么，然后发现一次操作就是把区间左半部分和右半部分交叉放置，所以操作 $(1,i\times 2)$ 时，$i$ 会移到 $i\times 2$。如果 $i\times 2>n$ 时，操作 $(i\times 2-n+1,n)$ 也能使 $i$ 移到 $n$。

虽然看着是 $\log$ 级别，但在随机数据下操作次数少到飞起，可以控制在 $6000$ 次操作以内，绰绰有余，但是会被特殊的构造数据（也就是 #77）卡飞。所以我们只需要随机扰动一下，扰动 $10$ 次，原排列基本就变得和随机数据没什么区别，然后直接这么做就通过了。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, a[3005], b[3005], p[3005], c[3005];
mt19937 rd(time(0));
void update(int l, int r){
	vector<int> a, b;
	for(int i = l; i <= (l + r - 1) / 2; i++) b.push_back(p[i]);
	for(int i = (l + r - 1) / 2 + 1; i <= r; i++) a.push_back(p[i]);
	int pos = l - 1;
	for(int i = 0; i < b.size(); i++){
		p[++pos] = a[i];
		p[++pos] = b[i];
	}
	if(a.size() > b.size()) p[++pos] = a.back();
	for(int i = 1; i <= n; i++) c[p[i]] = i;
}
int main(){
	cin >> n;
	for(int i = 1; i <= n; i++){
		cin >> a[i];
        b[i] = a[i];
		c[i] = a[i];
		p[a[i]] = i;
	}
	vector<pair<int, int> > ans;
	for(int i = n; i >= 1; i--){
		int tmp = c[i];
		if(tmp == i) continue;
		while(tmp * 2 <= i){
			ans.push_back({1, tmp * 2});
			update(1, tmp * 2);
			tmp *= 2;
		}
		if(tmp == i) continue;
		ans.emplace_back(tmp * 2 - i + 1, i);
		update(tmp * 2 - i + 1, i);
	}
    while(ans.size() > 8848){
        for(int i = 1; i <= n; i++){
            a[i] = b[i];
            p[a[i]] = i;
            c[i] = a[i];
        }
        ans.clear();
        for(int i = 1; i <= 10; i++){
            int l = rd() % n + 1, r = rd() % n + 1;
            while(l >= r) l = rd() % n + 1, r = rd() % n + 1;
            ans.push_back({l, r});
            update(l, r);
        }
    	for(int i = n; i >= 1; i--){
    		int tmp = c[i];
    		if(tmp == i) continue;
    		while(tmp * 2 <= i){
    			ans.push_back({1, tmp * 2});
    			update(1, tmp * 2);
    			tmp *= 2;
    		}
    		if(tmp == i) continue;
    		ans.emplace_back(tmp * 2 - i + 1, i);
    		update(tmp * 2 - i + 1, i);
    	}
    }
	cout << ans.size() << "\n";
	reverse(ans.begin(), ans.end());
	for(auto i : ans) cout << i.first << " " << i.second << "\n";
	return 0;
}
```
