史山题。
### 思路
第一问模拟即可。

不难发现当我们删掉一种颜色后只会增加可以删除的颜色。因此我们考虑能删就删。考虑删掉一种颜色后会新增哪些可以删掉的颜色，发现删掉一种颜色后只有可能影响到他的两个格子四个方向遇到的第一个颜色。证明很简单，如果两种颜色没有在同行同列出现过，那么就不可能找到一个格子使得他的两个方向同时出现这两种颜色，也就不存在阻挡关系。此时我们只需要写一个类似广搜的东西，每次取出一个颜色删掉然后加入新的可以删掉的颜色。由于我用了 set 维护每一行每一列，复杂度 $O(n\log n)$，带大常数。
### 代码
超级史。
```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 2e5 + 5;

map <int, int> mp[N], mp1[N];// 维护格子颜色
set <int> x[N], xx[N], y[N], yy[N];// 维护每一行每一列的节点，维护查找某一节点某个方向最近节点的操作
bool vis[N];

int r, c, n, m, ans;

struct Node {
    int a, b;
    char c, d;
};

vector <Node> v;

struct node {
    int a, b;
};

vector <node> D[N];// 记录每种颜色的位置

queue <node> q;

void check(int cl) {// 判断某种颜色是否能删掉
    // cout << cl << '\n';
    if(cl == 0 || vis[cl]) {
        return;
    }

    auto it = x[1].begin(), it1 = x[1].begin();
    Node res;

    if(D[cl][0].a == D[cl][1].a) {// 在同一行
        int w = D[cl][0].a;
        int mid = (D[cl][0].b + D[cl][1].b) / 2;// 发现取 mid 不劣

        if(mp[w][mid]) {
            return;
        }

        it = x[w].lower_bound(mid);
        it --;
        it1 = x[w].upper_bound(mid);

        if(mp[w][*it] == mp[w][*it1] && mp[w][*it1] == cl) {
        res = {w, mid, 'L', 'R'};
            mp[w][*it] = mp[w][*it1] = 0;
            y[*it].erase(w);
            x[w].erase(*it);
            y[*it1].erase(w);
            x[w].erase(*it1);
            v.push_back(res);
            q.push({D[cl][0].a, D[cl][0].b});
        q.push({D[cl][1].a, D[cl][1].b});
        vis[cl] = 1;
        }
    }
    else if(D[cl][0].b == D[cl][1].b) {// 同列
        int mid = (D[cl][0].a + D[cl][1].a) / 2;
        int w = D[cl][0].b;

        if(mp[mid][w]) {
            return;
        }

        it = y[w].lower_bound(mid);
        it --;
        it1 = y[w].upper_bound(mid);

        if(mp[*it][w] == mp[*it1][w] && mp[*it1][w] == cl) {
        res = {mid, w, 'U', 'D'};
            mp[*it][w] = mp[*it1][w] = 0;
            x[*it].erase(w);
            y[w].erase(*it);
            x[*it1].erase(w);
            y[w].erase(*it1);
            v.push_back(res);
            q.push({D[cl][0].a, D[cl][0].b});
        q.push({D[cl][1].a, D[cl][1].b});
        vis[cl] = 1;
        }
    }
    else {// 在不同行同列的情况下发现最多只有两个空格子满足条件。
        int a = D[cl][0].a, b = D[cl][1].b;
        res.a = a, res.b = b;

        if(!mp[a][b]) {
            // cout << D[cl][1].a << ' ' << D[cl][0].b << '\n';

            if(a > D[cl][1].a) {
                // cout << 'U' << '\n';
            res.c = 'U';
                it = y[b].lower_bound(a);
                it --;
            }
            else {
                // cout << 'D' << '\n';
            res.c = 'D';
                it = y[b].upper_bound(a);
            }

            if(b > D[cl][0].b) {
                // cout << 'L' << '\n';
            res.d = 'L';
                it1 = x[a].lower_bound(b);
                it1 --;
            }
            else {
                // cout << 'R' << '\n';
            res.d = 'R';
                it1 = x[a].upper_bound(b);
            }
        }

        if(mp[a][*it1] == mp[*it][b] && mp[a][*it1] == cl) {
        mp[a][*it1] = mp[*it][b] = 0;
        x[*it].erase(b);
        y[b].erase(*it);
        y[*it1].erase(a);
        x[a].erase(*it1);
        v.push_back(res);
        q.push({D[cl][0].a, D[cl][0].b});
        q.push({D[cl][1].a, D[cl][1].b});
        vis[cl] = 1;
        return;
        }

        // cout << cl << ' ' << a << ' ' << b << ' ' << *it1 << ' ' << *it << '\n';
        swap(D[cl][0], D[cl][1]);
        a = D[cl][0].a, b = D[cl][1].b;
        res.a = a, res.b = b;

        if(!mp[a][b]) {
            // cout << D[cl][1].a << ' ' << D[cl][0].b << '\n';
            
            if(a > D[cl][1].a) {
            res.c = 'U';
                it = y[b].lower_bound(a);
                it --;
            }
            else {
            res.c = 'D';
                it = y[b].upper_bound(a);
            }

            if(b > D[cl][0].b) {
            res.d = 'L';
                it1 = x[a].lower_bound(b);
                it1 --;
            }
            else {
            res.d = 'R';
                it1 = x[a].upper_bound(b);
            }
        }

        if(mp[a][*it1] == mp[*it][b] && mp[a][*it1] == cl) {
        mp[a][*it1] = mp[*it][b] = 0;
        x[*it].erase(b);
        y[b].erase(*it);
        y[*it1].erase(a);
        x[a].erase(*it1);
        v.push_back(res);
        q.push({D[cl][0].a, D[cl][0].b});
        q.push({D[cl][1].a, D[cl][1].b});
        vis[cl] = 1;
        return;
        }

        // cout << cl << ' ' << a << ' ' << b << ' ' << *it1 << ' ' << *it << '\n';
    }
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    cin >> r >> c >> n;

    for(int i = 1; i <= r; i ++) {
        x[i].insert(0), x[i].insert(c + 1);
    }

    for(int i = 1; i <= c; i ++) {
        y[i].insert(0), y[i].insert(r + 1);
    }

    for(int i = 1; i <= n; i ++) {
        int a, b, c, d;
        cin >> a >> b >> c >> d;
        mp[a][b] = i;
        mp[c][d] = i;
        x[a].insert(b);
        x[c].insert(d);
        y[b].insert(a);
        y[d].insert(c);
            D[i].push_back({a, b});
            D[i].push_back({c, d});
    }

    for(int i = 1; i <= r; i ++) {
        mp1[i] = mp[i];
        xx[i] = x[i];
    }

    for(int i = 1; i <= c; i ++) {
        yy[i] = y[i];
    }

    cin >> m;

    for(int i = 1; i <= m; i ++) {
    int a, b;
	char c, d;
			cin >> a >> b >> c >> d;

			if(c == d) {
				continue;
			}

			if(mp[a][b] != 0) {
				continue;
			}

			int X1, X2, Y1, Y2;
	    	auto it = x[1].begin(), it1 = x[1].begin();

			if(c == 'U') {
				it = y[b].lower_bound(a);
				it --;
				Y1 = b;
				X1 = *it;
			}
			else if(c == 'D') {
				it = y[b].upper_bound(a);
				Y1 = b;
				X1 = *it;
			}
			else if(c == 'L'){
				it = x[a].lower_bound(b);
				it --;
				X1 = a;
				Y1 = *it;
			}
			else {
				it = x[a].upper_bound(b);
				X1 = a;
				Y1 = *it;
			}

			if(d == 'U') {
				it1 = y[b].lower_bound(a);
				it1 --;
				Y2 = b;
				X2 = *it1;
			}
			else if(d == 'D') {
				it1 = y[b].upper_bound(a);
				Y2 = b;
				X2 = *it1;
			}
			else if(d == 'L'){
				it1 = x[a].lower_bound(b);
				it1 --;
				X2 = a;
				Y2 = *it1;
			}
			else {
				it1 = x[a].upper_bound(b);
				X2 = a;
				Y2 = *it1;
			}

	        // cout << X1 << ' ' << Y1 << ' ' << X2 << ' ' << Y2 << '\n';

		 	if(mp[X1][Y1] != mp[X2][Y2] || mp[X1][Y1] == 0) {
				continue;
			}
			else {
	            // cout << "Yes\n" << a << ' ' << b << ' ' << c << ' ' << d << '\n';
				ans ++;
				mp[X1][Y1] = mp[X2][Y2] = 0;
	            x[X1].erase(Y1);
	            y[Y1].erase(X1);
	            x[X2].erase(Y2);
	            y[Y2].erase(X2);
			}
		}

		cout << ans << '\n';

		for(int i = 1; i <= r; i ++) {
	        x[i] = xx[i];
	        mp[i] = mp1[i];
		}

	for(int i = 1; i <= c; i ++) {
	    y[i] = yy[i];
	}

	for(int i = 1; i <= n; i ++) {
	    check(i);
	}

    while(q.size()) {
    	auto it = x[1].begin();
    	node u = q.front();
	    // cout << u.a << ' ' << u.b << '\n';
	    q.pop();
	    it = x[u.a].lower_bound(u.b);
	    check(mp[u.a][*it]);
	    it = x[u.a].lower_bound(u.b);
	    it --;
	    check(mp[u.a][*it]);
	    it = y[u.b].lower_bound(u.a);
	    check(mp[*it][u.b]);
	    it = y[u.b].lower_bound(u.a);
	    it --;
	    check(mp[*it][u.b]);
	}

    cout << v.size() << '\n';

    for(auto it : v) {
    	cout << it.a << ' ' << it.b << ' ' << it.c << ' ' << it.d << '\n';
	}
	
    return 0;
}
```
