这么老的一道模板题是被人遗弃了吗？

### 前言

笔者 CSP 刚考炸缸的第三天，闲来无事决定肝一把 AC 自动机（发癫）。看了看发现似乎比 KMP 好理解，所以做了两道模板题的简化版~~还不会正常版~~就开始写题解巩（zhuan）固（qu）知（gu）识（zhi）了。

注：千万不要因为这个看上去高级的名字而畏惧，一点点学即可弄懂。

### 算法简介

其实，你只需要会字典树（再了解一点 KMP 最好），就可以学会 AC 自动机了。

众所周知，KMP 为单模式串匹配算法，其核心思想就是把已经判断过的区间直接跳过以达到线性复杂度，也即对于每个前缀预处理找出**最长公共前后缀**，而后一个一个字符判断，若**失配**则将已经判断过的子串视为后缀，跳至最长前缀从而省去多余判断。

那如果是多模式串呢？我们考虑把模式串放到字典树上，此时公共前缀部分已经被处理出来了，所以只需要找到公共后缀即可（即所谓的**失配指针**）。

那如何找呢？这里先放一张 OI-Wiki 上的图：

![](https://oi-wiki.org/string/images/trie1.png)

假设现在我们到了 $11$ 号节点，即已经判断完了 $1-2-6-11$ 这条链上的所有字符，接下来跳到哪里可以节省最多的判断时间呢？

也就是说，我们要找到一条以 $1$ 号节点为起始节点的**最长链**，使得此链为 $1-2-6-11$（即 $a-b-a$）这条链的后缀，显然为 $1-3-7$（即 $b-a$）。这时直接从 $7$ 号节点开始判断即可，省去了多余的判断，从而提高了效率。

所以，构建适配指针的本质就是对以根节点为端点至当前节点的一条链找到另一条以**根节点为端点的链**使得此链为原链的**后缀且最长**（因为更短的必然可以从这条链再跳一次过去）。这显然可以从一个节点的父节点转移过来，所以使用 bfs 解决即可：

- 若当前没有节点了，直接连到父节点所指的下一个即可。

- 否则还是连到父节点所指的下一个（最长后缀的下一个）。

```cpp
void getfail(){//bfs 构建失配指针
	queue<int> q;
	for (int i = 0; i < 26; i ++)
		if (a[0].son[i])//初始化第一层
			a[a[0].son[i]].fail = 0, q.push(a[0].son[i]);
	while (!q.empty()){
		int now = q.front(), f = a[now].fail;
		q.pop();
		for (int i = 0; i < 26; i ++)
			if (a[now].son[i])//存在儿子则继承父节点
				a[a[now].son[i]].fail = a[f].son[i], q.push(a[now].son[i]);//连到父节点指针下一个并入队
			else a[now].son[i] = a[f].son[i];//否则直接连到父节点指针下一个（造出一个节点）
	}
}
```

接下来的查询就很简单了，先一个一个字符地跳，每个字符尝试跳到相应的失配指针处，找与当前字符一样的后缀并标记次数以备最后输出出现最多的字符串。

```cpp
void query(){//查找文本串
	int id = 0, now = a[id].son[t[0] - 97], sum = 0, l = t.size();//now 为当前层字符的儿子（即后缀的末尾节点）
	for (int i = 0; i < l; id = a[id].son[t[i ++] - 97], now = a[id].son[t[i] - 97])
		while (now)//不断找当前字符一样的后缀
			vis[a[now].flag] ++, now = a[now].fail;//标记并继续跳
}
```

### 代码实现

其实懂了原理之后还是很好打的。时间复杂度最差是二次的，笔者太菜了不会优化，所以只能献上粗暴的代码。。。

```cpp
#include <bits/stdc++.h>
using namespace std;
struct node{
	int son[30], fail, flag;
	void clear(){memset(son, 0, sizeof(son)), fail = flag = 0;}
}a[1000010];
int n, num, ans, vis[160];
string s[160], t;
void insert(string now, int sp){//插入
	int id = 0, l = now.size();
	for (int i = 0; i < l; i ++)
		id = a[id].son[now[i] - 97] ? a[id].son[now[i] - 97] :
		a[id].son[now[i] - 97] = ++ num;
	a[id].flag = sp;//末尾标记
}
void getfail(){//bfs 构建失配指针
	queue<int> q;
	for (int i = 0; i < 26; i ++)
		if (a[0].son[i])//初始化第一层
			a[a[0].son[i]].fail = 0, q.push(a[0].son[i]);
	while (!q.empty()){
		int now = q.front(), f = a[now].fail;
		q.pop();
		for (int i = 0; i < 26; i ++)
			if (a[now].son[i])//存在儿子
				a[a[now].son[i]].fail = a[f].son[i], q.push(a[now].son[i]);//连到下一个并入队 
			else a[now].son[i] = a[f].son[i];
	}
}
void query(){//查找文本串
	int id = 0, now = a[id].son[t[0] - 97], sum = 0, l = t.size();
	for (int i = 0; i < l; id = a[id].son[t[i ++] - 97], now = a[id].son[t[i] - 97])
		while (now)//不断找当前字符一样的后缀
			vis[a[now].flag] ++, now = a[now].fail;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	while (cin >> n && n){
		for (int i = 0; i <= num; i ++)a[i].clear();
		memset(vis, 0, sizeof(vis)), ans = num = 0;
		for (int i = 1; i <= n && cin >> s[i]; i ++)insert(s[i], i);
		cin >> t;
		getfail(), query();
		for (int i = 1; i <= n; i ++)ans = max(ans, vis[i]);//取最值
		cout << ans << '\n';
		for (int i = 1; i <= n; i ++)
			if (vis[i] == ans)cout << s[i] << '\n';
	}
	return 0;
}
```
