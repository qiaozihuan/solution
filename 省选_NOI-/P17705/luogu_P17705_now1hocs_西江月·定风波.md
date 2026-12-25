比较平凡的模拟，不难也不简单。个人 $4.8$。

动态维护每个人当前筹码数，能用的牌，是否梭哈，是否弃牌，是否破产，下注多少。再维护当前轮是否结束，最后维护个牌堆即可。

没啥封装要求，当然可以把牌型封装一下。

主要是讲几个技巧：

1. 第一轮的时候可以直接根据下注数目是否等于拥有筹码数判断是否全下。
2. 可以写个函数取花色和数值。
3. 第二个人第二轮可以暴力枚举每张牌加进去。

写的时候就一轮一轮写，注意大小关系是否严格，A 的相关处理，多调调就过了。

下面是我的写法，可谓力大砖飞，代码也不长，$8\text{KB}$ 多点（抛开调试我只写了 $40$ 分钟样子），而且一大堆复制粘贴。

这场我切了 AGH，致敬一波越南小哥！！！

```cpp
#include<bits/stdc++.h>
#define rep(i, a, b) for (int i = a; i <= b; i++)
using namespace std;
int T, c[8], inc[8];
bool gmv[8], gup[8], allin[8], rover;
vector<int> vec[8];
queue<int> Pol;
int gcol(int x){
	return (x + 12) / 13;
}
int gnum(int x){
	return (x - 1) % 13 + 1;
}
struct PGroup{
	int typ, mx;
	PGroup(){
		typ = mx = 0;
	}
	PGroup(int x, int y){
		typ = x;
		mx = y;
	}
	bool operator < (PGroup b) const {
		if (typ != b.typ)
			return typ < b.typ;
		else if (mx == 1)
			return 0;
		else if (b.mx == 1)
			return 1;
		else
			return mx < b.mx;
	}
	bool operator > (PGroup b) const {
		if (typ != b.typ)
			return typ > b.typ;
		else if (b.mx == 1)
			return 0;
		else if (mx == 1)
			return 1;
		else
			return mx > b.mx;
	}
	bool operator == (PGroup b) const {
		return typ == b.typ && mx == b.mx;
	}
	bool operator <= (PGroup b) const {
		return *this < b || *this == b;
	}
	bool operator >= (PGroup b) const {
		return *this > b || *this == b;
	}
}res[8];
PGroup calc(vector<int> &vec){
	int N = vec.size();
	--N;
	PGroup ans;
	rep(A, 0, N)
		rep(B, A + 1, N)
			rep(C, B + 1, N)
				rep(D, C + 1, N)
					rep(E, D + 1, N){
						if (gcol(vec[A]) == gcol(vec[B]) && gcol(vec[A]) == gcol(vec[C]) && gcol(vec[A]) == gcol(vec[D]) && gcol(vec[A]) == gcol(vec[E])){
							ans = max(ans, PGroup(5, max(max(gnum(vec[A]), gnum(vec[B])), max(max(gnum(vec[C]), gnum(vec[D])), gnum(vec[E])))));
							if (gnum(vec[A]) == 1 || gnum(vec[B]) == 1 || gnum(vec[C]) == 1 || gnum(vec[D]) == 1 || gnum(vec[E]) == 1)
								ans = PGroup(5, 1);
						}else{
							int tmp[6] = {gnum(vec[A]), gnum(vec[B]), gnum(vec[C]), gnum(vec[D]), gnum(vec[E])};
							sort(tmp, tmp + 5);
							if (tmp[0] == 1 && tmp[4] == 13 && tmp[3] == 12 && tmp[2] == 11 && tmp[1] == 10)
								ans = max(ans, PGroup(4, 1));
							if (tmp[0] == tmp[1] - 1 && tmp[1] == tmp[2] - 1 && tmp[2] == tmp[3] - 1 && tmp[3] == tmp[4] - 1)
								ans = max(ans, PGroup(4, max(max(tmp[1], tmp[2]), max(max(tmp[3], tmp[4]), tmp[0]))));
						}
					}
	rep(A, 0, N)
		rep(B, A + 1, N)
			rep(C, B + 1, N){
				if (gnum(vec[A]) == gnum(vec[B]) && gnum(vec[B]) == gnum(vec[C]))
					ans = max(ans, PGroup(3, gnum(vec[A])));
			}
	rep(A, 0, N)
		rep(B, A + 1, N)
			if (gnum(vec[A]) == gnum(vec[B]))
				ans = max(ans, PGroup(2, gnum(vec[A])));
	rep(A, 0, N)
		ans = max(ans, PGroup(1, gnum(vec[A])));
	return ans;
}
void GPoker(int i){
	if (gmv[i])
		return;
	rep(j, 1, 2){
		vec[i].emplace_back(Pol.front());
		Pol.pop();
	}
}
void ShowPoker(){
	vector<int> qaq;
	rep(j, 1, 3){
		qaq.emplace_back(Pol.front());
		Pol.pop(); 
	}
	rep(j, 1, 5){
		if (gmv[j] || gup[j])
			continue;
		for (auto u : qaq)
			vec[j].emplace_back(u);
	}
}
void ShowPokerII(){
	vector<int> qaq;
	rep(j, 1, 2){
		qaq.emplace_back(Pol.front());
		Pol.pop(); 
	}
	rep(j, 1, 5){
		if (gmv[j] || gup[j])
			continue;
		for (auto u : qaq)
			vec[j].emplace_back(u);
	}
}
void chkGU(){
	int cnt = 0;
	rep(i, 1, 5)
		if (!gmv[i] && !gup[i])
			cnt++;
	if (cnt == 1){
		int sum = 0;
		rep(i, 1, 5)
			sum += inc[i];
		rep(i, 1, 5){
			inc[i] = 0;
			if (!gup[i] && !gmv[i])
				c[i] += sum;
		}
		rover = 1;
		rep(i, 1, 5){
			if (c[i] == 0)
				gmv[i] = 1;
		}
	}
}
void R1(int i){
	if (rover)
		return;
	if (gmv[i])
		return;
	int tinc = inc[i];
	switch (i){
		case 1:
			if (c[i] < 15)
				gup[i] = 1;
			else if (gcol(vec[i][0]) == gcol(vec[i][1]))
				inc[i] += 5;
			else
				gup[i] = 1;
			break;
		case 2:
			if (c[i] >= 15)
				inc[i] += 5;
			else if (gnum(vec[i][0]) == 1 && gnum(vec[i][1]) == 1)
				inc[i] = c[i];
			else
				gup[i] = 1;
			break;
		case 3:
			if (c[i] >= 15){
				if (gnum(vec[i][0]) == 1 || gnum(vec[i][1]) == 1)
					inc[i] += 5;
				else if (abs(gnum(vec[i][0]) - gnum(vec[i][1])) < 3)
					inc[i] += 5;
				else
					gup[i] = 1;
			}else{
				if (gnum(vec[i][0]) == 1 || gnum(vec[i][1]) == 1)
					inc[i] = c[i];
				else if (abs(gnum(vec[i][0]) - gnum(vec[i][1])) < 3)
					inc[i] = c[i];
				else
					gup[i] = 1;
			}
			break;
		case 4:
			if (c[i] >= 15){
				if (gnum(vec[i][0]) == 1 || gnum(vec[i][1]) == 1)
					inc[i] += 5;
				else if (gnum(vec[i][0]) > 11 || gnum(vec[i][1]) > 11)
					inc[i] += 5;
				else
					gup[i] = 1;
			}else{
				if (gnum(vec[i][0]) == 1 || gnum(vec[i][1]) == 1)
					inc[i] = c[i];
				else if (gnum(vec[i][0]) > 11 || gnum(vec[i][1]) > 11)
					inc[i] = c[i];
				else
					gup[i] = 1;
			}
			break;
		case 5:
			int ccnt = 0;
			rep(j, 1, 4)
				if (inc[j])
					ccnt++;
			if (ccnt == 1){
				if (c[i] >= 15)
					inc[i] += 5;
				else
					inc[i] = c[i];
			}else
				gup[i] = 1;
			break;
	}
	if (inc[i] == c[i])
		allin[i] = 1;
	c[i] -= (inc[i] - tinc);
	chkGU();
}
void R2(int i){
	if (rover)
		return;
	if (gmv[i] || gup[i] || allin[i])
		return;
	int tinc = inc[i];
	vector<int> tmp;
	bool pan;
	int mx, N;
	switch (i){
		case 1:
			inc[i] += 5;
			break;
		case 2:
			tmp.clear();
			for (int j = 0; j < vec[i].size(); j++)
				tmp.emplace_back(vec[i][j]);
			pan = 0;
			if (calc(tmp) >= PGroup(2, 0))
				pan = 1;
			else{
				for (int i = 1; i <= 52; i++){
					tmp.emplace_back(i);
					if (calc(tmp) >= PGroup(4, 0)){
						pan = 1;
						break;
					}
					tmp.pop_back();
				}
			}
			if (pan){
				inc[i] += 5;
			}else
				gup[i] = 1;
			break;
		case 3:
			tmp.clear();
			for (int j = 2; j < vec[i].size(); j++)
				tmp.emplace_back(vec[i][j]);
			pan = 0;
			N = tmp.size();
			--N;
			rep(j, 0, N)
				rep(k, j + 1, N)
					if (gnum(tmp[j]) == gnum(tmp[k]) && (gnum(tmp[j]) != gnum(vec[i][0]) && gnum(tmp[j]) != gnum(vec[i][1]))){
						pan = 1;
						break;
					}
			if (pan){
				gup[i] = 1;
			}else{
				inc[i] += 5;
			}
			break;
		case 4:
			mx = 0;
			for (int j = 2; j < vec[i].size(); j++){
				if (gnum(vec[i][j]) == 1){
					mx = 1;
					break;
				}
				mx = max(mx, gnum(vec[i][j]));
			}
			if (max(PGroup(0, gnum(vec[i][0])), PGroup(0, gnum(vec[i][1]))) >= PGroup(0, mx)){
				inc[i] += 5;
			}else
				gup[i] = 1;
			break;
		case 5:
			inc[i] += 5;
			break;
	}
	c[i] -= (inc[i] - tinc);
	chkGU();
}
void R3(int i){
	if (rover)
		return;
	if (gmv[i] || gup[i] || allin[i])
		return;
	vector<int> tmp;
	bool pan;
	int N;
	PGroup awa;
	int tinc = inc[i];
	switch (i){
		case 1:
			if (calc(vec[i]) >= PGroup(2, 0)){
				inc[i] += 5;
			}else
				gup[i] = 1; 
			break;
		case 2:
			tmp.clear();
			for (int j = 2; j < vec[i].size(); j++)
				tmp.emplace_back(vec[i][j]);
			pan = 1;
			N = tmp.size();
			N--;
			rep(A, 0, N)
				rep(B, A + 1, N)
					rep(C, B + 1, N)
						rep(D, C + 1, N)
							if (gcol(tmp[A]) == gcol(tmp[B]) && gcol(tmp[A]) == gcol(tmp[C]) && gcol(tmp[A]) == gcol(tmp[D])){
								pan = 0;
								break;
							}
			if (pan){
				inc[i] += 5;
			}else
				gup[i] = 1;
			break;
		case 3:
			inc[i] += 5;
			break;
		case 4:
			awa = calc(vec[i]);
			if (awa >= PGroup(3, 0)){
				inc[i] += 5;
			}else if (awa >= PGroup(2, 0)){
				tmp.clear();
				for (int j = 2; j < vec[i].size(); j++)
					tmp.emplace_back(gnum(vec[i][j]));
				sort(tmp.begin(), tmp.end());
				if (tmp[0] == 1){
					swap(tmp[0], tmp[4]);
					sort(tmp.begin(), prev(tmp.end()));
				}
				if (PGroup(0, awa.mx) > PGroup(0, tmp[2])){
					inc[i] += 5;
				}else
					gup[i] = 1;
			}else
				gup[i] = 1;
			break;
		case 5:
			inc[i] += 5;
			break;
	}
	c[i] -= (inc[i] - tinc);
	chkGU();
}
void RFinal(){
	if (rover)
		return;
	int mx = -1; 
	rep(i, 1, 5)
		if (!gup[i] && !gmv[i]){
			mx = i;
			break;
		}
	rep(i, 1, 5)
		if (!gup[i] && !gmv[i])
			res[i] = calc(vec[i]);
	rep(i, 1, 5)
		if (!gup[i] && !gmv[i]){
			if (res[i] >= res[mx])
				mx = i;
			}
	int sum = 0;
	rep(i, 1, 5)
		sum += inc[i];
	rep(i, 1, 5){
		if (!gup[i] && !gmv[i])
			if (mx == i)
				c[i] += sum;
	}
	rep(i, 1, 5){
		if (c[i] == 0)
			gmv[i] = 1;
	} 
}
int main(){
#ifndef ONLINE_JUDGE
	clog << unitbuf;
#endif
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	rep(i, 1, 5)
		c[i] = 100;
	cin >> T;
	while (T--){
		rover = 0;
		rep(i, 1, 5){
			vec[i].clear();
			gup[i] = 0;
			inc[i] = 0;
			allin[i] = 0;
		}
		while (!Pol.empty())
			Pol.pop();
		for (int i = 1; i <= 15; i++){
			int x;
			cin >> x;
			Pol.push(x);
		}
		rep(i, 1, 5)
			GPoker(i);
		rep(i, 1, 5)
			R1(i);
		ShowPoker();
		rep(i, 1, 5)
			R2(i);
		ShowPokerII();
		rep(i, 1, 5)
			R3(i);
		RFinal();
	}
	rep(i, 1, 5)
		cout << c[i] << "\n";
	return 0;
}
```
