比赛结束前两分钟写完，但是没用了/ll。[调了两天](https://loj.ac/s?problemDisplayId=6904&submitter=0000pnc)。

那么大概的模拟思路就是用下标来表示指令，这样可以很方便地进行各种操作。这里不说了，想理解的自己看代码。

这里主要说一下要注意的点。

* 不能触发自己的 `TRIGGER` 指令。

* `SWAP` 时不是交换另一个机器人的两行指令，而是自己的一条指令与另一个机器人的一行指令交换。

* `MIRROR` 修改 `TRIGGER` 命令后面的命令时需要创建一个新的副本。

* `REPLACE` 时也要创建副本。原因是 `REPLACE` 完后面有可能会修改这个命令，两者不能共用一个下标。

* 读入时你读入的 `string` 必须是局部变量，定义成全局变量可能在递归读入的时候被修改。

* 如果像我一样执行命令之前判 `now > k`，会被全 `TRIGGER` 卡掉，所以要加个特判（见 `run` 函数第一行）

大概就这么多吧，之后想到新的坑点时还会更新。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

int n, m, k, now, tot;

struct opr {
	int typ, h, x, y, z;
	int trigger_typ, trigger_id;
	int replace_id;
	opr() {}
	opr(int t1, int t2, int t3, int t4, int t5, int t6, int t7, int t9) : typ(t1), h(t2), x(t3), y(t4), z(t5), trigger_typ(t6), trigger_id(t7), replace_id(t9) {}
} all[2000005];

void chk() {
	now++; if (now > k) exit(0);
}

struct rob {
	int op[25], ds[2];
} ro[105];

void SLACKOFF(int id, bool ist);
void MOVE(int id, int x, bool ist);
void SWAP(int id, int x, bool ist);
void MIRROR(int id, int x, bool ist);
void REPLACE(int id, int x, bool ist);
void runcommand(int id, int x, bool ist);
void ACTIVATE(int id, int x, bool ist);
void find_TRIGGER(int id, int tp, bool frm_ist);
void run(int id);

void SLACKOFF(int id, bool ist) {
	chk();
	printf("Robot %d slacks off.\n", id);
	if (id != ro[id].ds[1]) find_TRIGGER(ro[id].ds[1], 0, ist);
}
void MOVE(int id, int x, bool ist) {
	chk();
	ro[id].ds[all[x].h] = (ro[id].ds[all[x].h] + all[x].z) % n;
	if (!all[x].h) printf("Robot %d moves its left hand towards Robot %d.\n", id, ro[id].ds[all[x].h]);
	else printf("Robot %d moves its right hand towards Robot %d.\n", id, ro[id].ds[all[x].h]);
	if (id != ro[id].ds[1]) find_TRIGGER(ro[id].ds[1], 1, ist);
}
void SWAP(int id, int x, bool ist) {
	chk();
	printf("Robot %d swaps a line of command with Robot %d.\n", id, ro[id].ds[all[x].h]);
	swap(ro[ro[id].ds[all[x].h]].op[all[x].x], ro[id].op[all[x].y]);
	if (id != ro[id].ds[1]) find_TRIGGER(ro[id].ds[1], 2, ist);
}
void MIRROR(int id, int x, bool ist) {
	chk();
	printf("Robot %d modifies a line of command of Robot %d.\n", id, ro[id].ds[all[x].h]);
	if (all[ro[ro[id].ds[all[x].h]].op[all[x].x]].typ != 0 && all[ro[ro[id].ds[all[x].h]].op[all[x].x]].typ != 11) all[ro[ro[id].ds[all[x].h]].op[all[x].x]].h ^= 1;
	else if (all[ro[ro[id].ds[all[x].h]].op[all[x].x]].typ == 11) {
		all[++tot] = all[all[ro[ro[id].ds[all[x].h]].op[all[x].x]].trigger_id];
		all[tot].h ^= 1;
		all[ro[ro[id].ds[all[x].h]].op[all[x].x]].trigger_id = tot;
	}
	if (id != ro[id].ds[1]) find_TRIGGER(ro[id].ds[1], 3, ist);
}
void REPLACE(int id, int x, bool ist) {
	chk();
	printf("Robot %d replaces a line of command of Robot %d.\n", id, ro[id].ds[all[x].h]);
	all[++tot] = all[all[x].replace_id];
	ro[ro[id].ds[all[x].h]].op[all[x].x] = tot;
	if (id != ro[id].ds[1]) find_TRIGGER(ro[id].ds[1], 4, ist);
}
void runcommand(int id, int x, bool ist) {
	if (all[x].typ == 0) SLACKOFF(id, ist);
	if (all[x].typ == 1) MOVE(id, x, ist);
	if (all[x].typ == 2) SWAP(id, x, ist);
	if (all[x].typ == 3) MIRROR(id, x, ist);
	if (all[x].typ == 4) REPLACE(id, x, ist);
}
void ACTIVATE(int id, int x, bool ist) {
	chk();
	printf("Robot %d activates Robot %d.\n", id, ro[id].ds[all[x].h]);
	run(ro[id].ds[all[x].h]);
	if (id != ro[id].ds[1]) find_TRIGGER(ro[id].ds[1], 10, ist);
}
void find_TRIGGER(int id, int tp, bool frm_ist) {
	for (int i = 1; i <= m; i++) {
		if (all[ro[id].op[i]].typ == 11) {
			if (all[ro[id].op[i]].trigger_typ != 11 && all[ro[id].op[i]].trigger_typ == tp) {
				runcommand(id, all[ro[id].op[i]].trigger_id, 1); break;
			}
			else if (all[ro[id].op[i]].trigger_typ == 11 && frm_ist) {
				runcommand(id, all[ro[id].op[i]].trigger_id, 1); break;
			}
		}
	}
}
void run(int id) {
    if (k == now) exit(0);
	for (int i = 1; i <= m; i++) {
		if (all[ro[id].op[i]].typ < 5) runcommand(id, ro[id].op[i], 0);
		else if (all[ro[id].op[i]].typ == 10) ACTIVATE(id, ro[id].op[i], 0);
	}
}

int readcommand() {
    int tmp = ++tot, tmp1, tmp2, tmp3;
	string s; cin >> s;
	if (s == "SLACKOFF") all[tmp] = opr(0, 0, 0, 0, 0, 0, 0, 0);
	else if (s == "MOVE") {
		cin >> tmp1 >> tmp2;
		all[tmp] = opr(1, tmp1, 0, 0, tmp2, 0, 0, 0);
	}
	else if (s == "SWAP") {
		cin >> tmp1 >> tmp2 >> tmp3;
		all[tmp] = opr(2, tmp1, tmp2, tmp3, 0, 0, 0, 0);
	}
	else if (s == "MIRROR") {
		cin >> tmp1 >> tmp2;
		all[tmp] = opr(3, tmp1, tmp2, 0, 0, 0, 0, 0);
	}
	else if (s == "REPLACE") {
		cin >> tmp1 >> tmp2;
		int xx = readcommand();
		all[tmp] = opr(4, tmp1, tmp2, 0, 0, 0, 0, xx);
	}
	else if (s == "ACTIVATE") {
		cin >> tmp1;
		all[tmp] = opr(10, tmp1, 0, 0, 0, 0, 0, 0);
	}
	else if (s == "TRIGGER") {
		string t; cin >> t; int xx = readcommand();
		if (t == "SLACKOFF:") all[tmp] = opr(11, 0, 0, 0, 0, 0, xx, 0);
		else if (t == "MOVE:") all[tmp] = opr(11, 0, 0, 0, 0, 1, xx, 0);
		else if (t == "SWAP:") all[tmp] = opr(11, 0, 0, 0, 0, 2, xx, 0);
		else if (t == "MIRROR:") all[tmp] = opr(11, 0, 0, 0, 0, 3, xx, 0);
		else if (t == "REPLACE:") all[tmp] = opr(11, 0, 0, 0, 0, 4, xx, 0);
		else if (t == "ACTIVATE:") all[tmp] = opr(11, 0, 0, 0, 0, 10, xx, 0);
		else if (t == "TRIGGER:") all[tmp] = opr(11, 0, 0, 0, 0, 11, xx, 0);
	}
    return tmp;
}

int main() {
	cin >> n >> m >> k;
	for (int i = 0; i < n; i++) {
		cin >> ro[i].ds[0] >> ro[i].ds[1];
		for (int j = 1; j <= m; j++) {
			ro[i].op[j] = readcommand();
		}
	}
	int tt = n - 1;
	while (1) {
		tt = (tt + 1) % n;
		run(tt);
	}
}
```
