注意到一个 $18$ 位满足无三连相等的 $01$ 串可以映射到 $13$ 位任意 $01$ 串。

:::info[可以代码计算得出]
```cpp
#include<iostream>

using namespace std;

const int B = 18;
bool b[B]; 

int main(){
	int cnt = 0;
	for(int i = 0; i < (1 << B); i++){
		for(int j = 0; j < B; j++){
			if(i & (1 << j)) b[j] = 1;
			else b[j] = 0;
		}
		bool fg = 0;
		for(int j = 2; j < B; j++){
			if(b[j-2] == b[j-1] && b[j-1] == b[j]) fg = 1;
		}
		if(fg) continue;
		cnt++;
	}
	cout << cnt << ' ' << (1 << 13) << '\n';
	// 8362 >= 8192
	return 0;
}

```
:::

为了拼接这些信息，我们可以令第一个数字与当前最后一个数字不等，这样就一定满足无三连相等，接下来拼接剩余串，我们为每种长度的所有字符串都找到另一个无三连相等的字符串匹配，显然短的和短的匹配，长的和长的匹配更优，于是得到以下代码。

:::info[剩余长度计算代码]
```cpp
#include<iostream>
#include<map>

using namespace std;

const int B = 18;
map<pair<int, int>, pair<int, int> > s1, s2;
bool b[B];

void nxt(pair<int, int> & c){
	c.first++;
	if(c.first == (1 << c.second)){
		c.second++;
		c.first = 0;
	}
}

int main(){
	pair<int, int> p = {0, 1};
	for(int len = 1; len < B; len++){
		for(int i = 0; i < (1 << len); i++){
			for(int j = 0; j < len; j++){
				if(i & (1 << j)) b[j] = 1;
				else b[j] = 0;
			}
			bool fg = 0;
			for(int j = 2; j < len; j++){
				if(b[j-2] == b[j-1] && b[j-1] == b[j]) fg = 1;
			}
			if(fg) continue;
			s1[p] = {i, len};
			s2[{i, len}] = p;
			nxt(p);
		}
	}
	for(int i = 1; i <= 12; i++) cout << s1[{(1 << i)-1, i}].second << ' ' << (i*3)/2 << '\n';
	return 0;
}
```
:::

发现长度没有超限，于是这题就做完了。

:::success[参考代码]
```cpp
#include<iostream>
#include<string>
#include<vector>
#include<map>

using namespace std;

const int B = 18, V = (1 << B) + 10;
int t, r, n, mp1[V], mp2[V]; string s, outp;
vector<int> v1, v2;
map<pair<int, int>, pair<int, int> > s1, s2;
bool b[B];

int encode(int x, bool b){
	if(b) return v1[x];
	else return v2[x];
}

int decode(int x, bool b){
	if(b) return mp1[x];
	else return mp2[x];
}

void inp(int len, int x){
	for(int i = 0; i < len; i++){
		outp.push_back('0' + ((x >> i)&1));
	}
}

void output(){
	cout << outp.size() << endl;
	cout << outp << endl;
}

void first(){
	cin >> n >> s;
	outp.clear();
	if(n % 12 != 0){
		int x = 0;
		for(int i = 0; i < n%12; i++){
			x |= ((s[i] - '0') << i);
		}
		pair<int, int> ec = s1[{x, n%12}];
		inp(ec.second, ec.first);
	}
	bool lst;
	if(outp.size()) lst = outp.back()-'0';
	else lst = 0;
	for(int i = n%12; i < n; i += 12){
		int x = 0;
		for(int j = 0; j < 12; j++){
			x |= ((s[i+j] - '0') << j);
		}
		inp(18, encode(x, lst^1));
		lst = outp.back()-'0';
	}
	output();
}

void second(){
	cin >> n >> s;
	outp.clear();
	if(n % 18 != 0){
		int x = 0;
		for(int i = 0; i < n%18; i++){
			x |= ((s[i] - '0') << i);
		}
		pair<int, int> dc = s2[{x, n%18}];
		inp(dc.second, dc.first);
	}
	bool lst;
	if(outp.size()) lst = s[n%18-1]-'0';
	else lst = 0;
	for(int i = n%18; i < n; i += 18){
		int x = 0;
		for(int j = 0; j < 18; j++){
			x |= ((s[i+j] - '0') << j);
		}
		inp(12, decode(x, lst^1));
		lst = s[i+17]-'0';
	}
	output();
}

void nxt(pair<int, int> & c){
	c.first++;
	if(c.first == (1 << c.second)){
		c.second++;
		c.first = 0;
	}
}

int main(){
	int cnt = 0;
	for(int i = 0; i < (1 << B); i++){
		for(int j = 0; j < B; j++){
			if(i & (1 << j)) b[j] = 1;
			else b[j] = 0;
		}
		bool fg = 0;
		for(int j = 2; j < B; j++){
			if(b[j-2] == b[j-1] && b[j-1] == b[j]) fg = 1;
		}
		if(fg) continue;
		if(b[0]){
			mp1[i] = v1.size();
			v1.push_back(i);
		}
		else{
			mp2[i] = v2.size();
			v2.push_back(i);
		}
		cnt++;
	}
	pair<int, int> p = {0, 1};
	for(int len = 1; len < B; len++){
		for(int i = 0; i < (1 << len); i++){
			for(int j = 0; j < len; j++){
				if(i & (1 << j)) b[j] = 1;
				else b[j] = 0;
			}
			bool fg = 0;
			for(int j = 2; j < len; j++){
				if(b[j-2] == b[j-1] && b[j-1] == b[j]) fg = 1;
			}
			if(fg) continue;
			s1[p] = {i, len};
			s2[{i, len}] = p;
			nxt(p);
		}
	}
	cin >> t >> r;
	if(r == 1){
		while(t--) first();
	}
	else{
		while(t--) second();
	}
	return 0;
}

```
:::
