## 毒瘤大模拟说是
题意很清楚，就是实现一个只有**定义变量、变量赋值、分支结构和结束程序**四个功能的语言。  
因为题目中有 `IF` 和 `ELSE` 的这种分支，所以我想到了**二叉树**，并用 $u$ 表示当前所在的层级，$v$ 表示当前语句的编号，分支总数为 $tot$，则将 $u$ 当作根节点，让 `IF` 为左儿子，`ELSE` 为右儿子（如果有的话），若遍历到 `END IF` 则**合并左右儿子**并更新这个根节点。

题目细节很多，下面仔细分析。
## 零、输入
可能是数据原因，输入后会有行末的 `\r`，请务必判断并删除。  
::::info[输入部分代码]
```cpp
if (s.back() == '\r')
	s.pop_back();
queue<string> q;
string str;
for (auto i : s) {
	if (i == ' ') {
		q.push(str);
		str.clear();
	} else {
		str += i;
	}
}
q.push(str);
```
::::
## 一、PARAM 判断
因为这个语句只会在开头出现一次且只用来定义变量，所以好判断。
::::info[PARAM 判断部分代码]
```cpp
q.pop();
while (!q.empty()) {
	string i = q.front();
	int num = i[0] - 'A';
	vis[1][num] = 2;
	q.pop();
}
```
::::
## 二、IF 判断
`IF` 的判断比较麻烦。  
1. 如果在 `IF` 之前已经有 `RETURN` 出现，那么这一条语句就不用判断变量未初始化，直接输出无法到达就行，但是**不能直接跳过**这一句，不然 `IF` 内部的代码会出问题，即本应该和 `IF` 一起无法到达的语句会被误认为可以到达。
2. 不用考虑 `IF` 语句的判断条件是否能满足，因为题目说“不管各条 `IF` 语句的布尔表达式是真还是假”，**就算是假**也要往 `IF` 内部走。

这样处理之后，`IF` 所在的大层级就会变成一个新的根节点，，而我们又新建了一个结点 $tot \gets tot + 1$，则 $u \gets v$ 且 $v \gets tot$，并直接把 $u$ 的变量定义情况映射到 $v$ 上就行了。
::::info[IF 判断部分代码]
```cpp
if (bre[v] == 2)
	Unreachable(T);
else
	Check(q, v);
u = v, v = ++tot;
fa[v] = u;
son[u][1] = v;
for (int i = 0; i < 26; i++)
	vis[v][i] = vis[u][i];
bre[v] = bre[u];
```
::::
## 三、ELSE 判断
`ELSE` 的情况就没有 `IF` 那么复杂，直接新建一个分支即 $tot \gets tot + 1$ 且 $v \gets tot$ 就可以了。
::::info[ELSE 判断部分代码]
```cpp
u = u, v = ++tot;
fa[v] = u;
son[u][2] = v;
for (int i = 0; i < 26; i++)
	vis[v][i] = vis[u][i];
bre[v] = bre[u];
```
::::
## 四、END IF 判断
这就是我前面所说的**合并左右儿子**并更新这个根节点。  
1. 若左右儿子中均有 `RETURN` 语句，则这个根节点不管是走 `IF` 还是 `ELSE` 都会走到 `RETURN` 并结束，直接打一个标记即可。
2. 若只有左儿子有 `RETURN` 语句，则要走到 `END IF` 后面的语句的话只能通过走 `ELSE` 这条路，所以只回溯右儿子即可。
3. 若只有右儿子有 `RETURN` 语句，则和第 2 点差不多，只回溯左儿子即可。
4. 若左右儿子中均无 `RETURN` 语句，则这个根节点既可以走 `IF` 到 `END IF`，又可以走 `ELSE` 到 `END IF`，所以合并左右儿子即可。

在这 4 类讨论完之后，将 $u$ 和 $v$ 回溯为根节点的 $u$ 和 $v$，就算处理完毕了。
::::info[END IF 判断部分代码]
```cpp
int l = son[u][1];
int r = son[u][2];
if (bre[l] == 2 && bre[r] == 2)
	bre[u] = 2;
else if (bre[l] == 2)
	Back(u, r), Back(u, r);
else if (bre[r] == 2)
	Back(u, l), Back(u, l);
else
	Back(u, l), Back(u, r);
v = u, u = fa[u];
fa[v] = u;
for (int i = 0; i < 26; i++)
	if (vis[v][i] == 1)
		vis[v][i] = 0;
```
::::
## 五、RETURN 判断
直接判断 `RETURN` 后跟的变量是否出现过即可，若在这一句之前已经有了更早且一定能实现的 `RETURN`，要输出无法到达。
::::info[RETURN 判断部分代码]
```cpp
if (bre[v] == 2)
	Unreachable(T);
else
	Check(q, v);
bre[v] = 2;
```
::::
## 六、变量赋值判断
注意被赋值的变量相当于被定义了，但如果出现类似 `A = A + 1` 且这一句之前 $A$ 没有被定义过的话，要认为 $A$ 是未初始化的变量，但这一句之后 $A$ 就算初始化了。
::::info[变量赋值判断部分代码]
```cpp
string a = q.front();
q.pop();
if (bre[v] == 2) {
	Unreachable(T);
	continue;
}
Check(q, v);
int num = a[0] - 'A';
vis[v][num] = min(vis[v][num] + 2, 2);
```
::::
## 总结
这一题的细节坑点基本都讲完了，总之不好做就是了，~~在没有优质 Hack 的情况下花了蒟蒻 1d 的时间 QwQ~~。希望这篇题解对您理解题意或做出此题有帮助。
::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define endl '\n'
const int N = 55;

string s;

int T, vis[N][N], bre[N];
int u, v = 1, tot = 1;
int fa[N], son[N][2];

void Initialized(int s, char c) {
	cout << "Line " << s << ": ";
	cout << "variable " << c << " ";
	cout << "might not have been initialized" << endl;
}

void Unreachable(int s) {
	cout << "Line " << s << ": ";
	cout << "unreachable code" << endl;
}

bool Capital(string s) {
	return (s.size() == 1 && 'A' <= s[0] && s[0] <= 'Z');
}

void Check(queue<string> q, int v) {
	set<char> s;
	while (!q.empty()) {
		string i = q.front();
		int num = i[0] - 'A';
		if (Capital(i) && vis[v][num] < 2)
			s.insert(i[0]);
		q.pop();
	}
	for (auto i : s)
		Initialized(T, i);
}

void Back(int u, int v) {
	for (int i = 0; i < 26; i++)
		if (vis[v][i] == 2)
			vis[u][i] = min(vis[u][i] + 1, 2);
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	while (getline(cin, s)) {
		T++;
		if (s.back() == '\r')
			s.pop_back();
		queue<string> q;
		string str;
		for (auto i : s) {
			if (i == ' ') {
				q.push(str);
				str.clear();
			} else {
				str += i;
			}
		}
		q.push(str);
		if (q.front() == "PARAM") {
			q.pop();
			while (!q.empty()) {
				string i = q.front();
				int num = i[0] - 'A';
				vis[1][num] = 2;
				q.pop();
			}
		} else if (q.front() == "IF") {
			if (bre[v] == 2)
				Unreachable(T);
			else
				Check(q, v);
			u = v, v = ++tot;
			fa[v] = u;
			son[u][1] = v;
			for (int i = 0; i < 26; i++)
				vis[v][i] = vis[u][i];
			bre[v] = bre[u];
		} else if (q.front() == "ELSE") {
			u = u, v = ++tot;
			fa[v] = u;
			son[u][2] = v;
			for (int i = 0; i < 26; i++)
				vis[v][i] = vis[u][i];
			bre[v] = bre[u];
		} else if (q.front() == "END") {
			int l = son[u][1];
			int r = son[u][2];
			if (bre[l] == 2 && bre[r] == 2)
				bre[u] = 2;
			else if (bre[l] == 2)
				Back(u, r), Back(u, r);
			else if (bre[r] == 2)
				Back(u, l), Back(u, l);
			else
				Back(u, l), Back(u, r);
			v = u, u = fa[u];
			fa[v] = u;
			for (int i = 0; i < 26; i++)
				if (vis[v][i] == 1)
					vis[v][i] = 0;
		} else if (q.front() == "RETURN") {
			if (bre[v] == 2)
				Unreachable(T);
			else
				Check(q, v);
			bre[v] = 2;
		} else {
			string a = q.front();
			q.pop();
			if (bre[v] == 2) {
				Unreachable(T);
				continue;
			}
			Check(q, v);
			int num = a[0] - 'A';
			vis[v][num] = min(vis[v][num] + 2, 2);
		}
	}
	return 0;
}

```
::::
