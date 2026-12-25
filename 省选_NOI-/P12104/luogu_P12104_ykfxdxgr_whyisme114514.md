### 题意简述

给定一棵有 $2n$ 个点的树，每个点有一个颜色，每种颜色恰好出现两次。允许交换任意两个点上的颜色，要求通过交换使得尽可能多的同色点相邻，并输出一组交换方案。

### 核心结论

最优答案等于树的最大匹配大小。

原因：

- 若最终有若干对同色点相邻，那么每一对同色点对应树的一条边；
- 同一个点不能同时属于两对，因此这些边两两不共端点，构成树的一个匹配；
- 所以最终相邻同色对数不超过最大匹配；
- 下面的构造可以取到最大匹配，因此最优值就是最大匹配。

示意图：

![](https://cdn.luogu.com.cn/upload/image_hosting/1qpp56qb.webp)

---

### 求最大匹配

树的最大匹配可以贪心求：从叶子往上，如果当前点还没有被匹配，就尽量把它和父亲匹配。

实现时用拓扑的方式：

1. 把所有度数为 $1$ 的点入队；
2. 取出叶子 $x$，找到它仍然有效的邻点 $y$；
3. 若存在，则匹配点 $x$ 与点 $y$，删除边 $(x,y)$，更新邻点度数；
4. 新产生的叶子继续入队。

这样得到的匹配就是最大匹配。

代码中，数组元素 $match1_i$ 表示与点 $i$ 同色的另一个点；数组元素 $match_i$ 表示最大匹配中与点 $i$ 匹配的点。

---

### 构造交换方案

把两类边都加入一个辅助图中：

- 同色边：连接点 $i$ 与点 $match1_i$；
- 匹配边：连接点 $i$ 与点 $match_i$。

因为每个点至多有一条同色边，也至多有一条匹配边，所以这个辅助图由若干条链和若干个环组成，并且边是交替出现的：同色边、匹配边、同色边、匹配边……

示意图：

![](https://cdn.luogu.com.cn/upload/image_hosting/3lup4sl2.webp)

对于每一条交替链/环，只需要沿着它重排颜色，使得所有匹配边两端颜色相同即可。代码中的做法是：

- 先把交替序列 $cyc$ 取出来；
- 将序列按奇偶位置分成两组；
- 组内按对称位置、错位位置两两交换颜色。

这样每条匹配边最终都会两端同色。依次执行输出的交换对即可。

遍历时分两轮：

- 第一轮从非匹配点开始，处理以非匹配点结尾的链；
- 第二轮从匹配点开始，处理剩余的环或链。

用标记数组 $vis2$ 防止重复处理。

---

### 复杂度

每个点、每条边只会被常数次处理，因此单组数据复杂度为 $O(n)$，总复杂度为 $O(\sum n)$。

---

### 参考代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t, n, w[201000], head[201000], tot, ru[201000], vis[201000], pos[101000], match1[201000], match[201000], vis2[201000];
vector<pair<int, int> > kuai;
struct node{
	int v, nxt;
}a[401000];
void add(int u, int v){
	a[++tot].v = v;
	a[tot].nxt = head[u];
	head[u] = tot;
}
queue<int> q;
void work(){
	while(!q.empty()) q.pop();
	kuai.clear();
	cin >> n;
	tot = 0;
	for(int i = 1;i <= 2 * n;i++) head[i] = ru[i] = vis[i] = match1[i] = match[i] = vis2[i] = 0;
	for(int i = 1;i <= n;i++) pos[i] = 0;
	for(int i = 1;i <= 2 * n;i++){
		cin >> w[i];
		if(!pos[w[i]]) pos[w[i]] = i;
        else{
            match1[i] = pos[w[i]];
            match1[pos[w[i]]] = i;
        }
	}
	for(int i = 1;i < 2 * n;i++){
		int u, v;
		cin >> u >> v;
		add(u, v);
		add(v, u);
		ru[u]++, ru[v]++;
	}
	for(int i = 1;i <= 2 * n;i++){
		if(ru[i] == 1){
			q.push(i);
		}
	}
	while(!q.empty()){
	    int x = q.front();
	    q.pop();
	    if(ru[x] != 1) continue;
	    int y = 0;
	    for(int i = head[x];i;i = a[i].nxt){
	        if(ru[a[i].v] > 0){ 
				y = a[i].v; 
				break; 
			}
	    }
	    if(y == 0){ 
			ru[x] = 0; 
			continue; 
		}
	    vis[x] = vis[y] = 1;
	    kuai.push_back(make_pair(x, y));
	    ru[x] = 0;
	    ru[y] = 0;
	    for(int i = head[y];i;i = a[i].nxt){
	        int v = a[i].v;
	        if(ru[v] > 0){
	            ru[v]--;
	            if(ru[v] == 1) q.push(v);
	        }
	    }
	}
	for(auto x : kuai){
		match[x.first] = x.second;
		match[x.second] = x.first; 
	}
	vector<pair<int, int> > ans;
	for(int _ = 1;_ <= 2;_++){
		for(int st = 1;st <= 2 * n;st++){
			if(vis2[st]) continue;
            if(_ == 1 && match[st] != 0) continue;
            if(_ == 2 && match[st] == 0) continue;
            vector<int> cyc;
            int now = st;
            while(true){
                vis2[now] = 1;
                cyc.push_back(now);
                int p = match1[now];
                if(vis2[p]) break;
                vis2[p] = 1;
                cyc.push_back(p);
                if(match[p] == 0) break;
                int s = match[p];
                if(vis2[s]) break;
                now = s;
            }
            for(int i = 0;i < cyc.size() / 2;i++){
                int j = cyc.size() / 2 - 1 - i;
                if(i < j){
                    int u = cyc[2 * i], v = cyc[2 * j];
                    if(u > v) swap(u, v);
                    ans.push_back(make_pair(u, v));
                }
                int temp = cyc.size() / 2;
                int h = (((temp) - 2 - i) % (temp) + (temp)) % (temp);
                if(i < h){
                    int u = cyc[2 * i + 1], v = cyc[2 * h + 1];
                    if(u > v) swap(u, v);
                    ans.push_back(make_pair(u, v));
                }
            }
		}
	}
	cout << ans.size() << "\n";
	for(auto x : ans){
		cout << x.first << " " << x.second << "\n";
	}
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
	cout.tie(0);
	cin >> t;
    while(t--) work();
    return 0;
}
