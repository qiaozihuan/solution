注意到最大长度为 $\left\lfloor \frac{3}{2}n \right\rfloor$，启发我们可以将 $\texttt{00}$、$\texttt{01}$、$\texttt{10}$、$\texttt{11}$ 通过插入一个数来重新编码。

可用的编码显然有 $\texttt{010}$、$\texttt{001}$、$\texttt{110}$、$\texttt{100}$、$\texttt{011}$、$\texttt{101}$。

我们考虑使用编码规则（忽略中间位）：

1、$\texttt{00} \rightarrow \texttt{010}$。

2、$\texttt{01} \rightarrow \texttt{001},\texttt{011}$。

3、$\texttt{10} \rightarrow \texttt{100},\texttt{110}$。

4、$\texttt{11} \rightarrow \texttt{101}$。

然而这样是不行的，如果出现了 $\texttt{011001}$，无法根据规则得出合法的加密串。

问题出在哪呢？

问题在于编码中连续的两个 $\texttt{0}$、$\texttt{1}$，在上面给出的情况中 $\texttt{0110}$ 只有唯一的一种编码方式 $\texttt{001100}$，导致后面如果右边跟上 $\texttt{01} \rightarrow \texttt{001},\texttt{011}$，就一定会出现 $\texttt{000}$ 的情况，左边同理，显然我们的编码规则需要重新设计。

注意到我们忽略了 $\texttt{001}$、$\texttt{011}$ 中间插入的数，我们可以充分利用这个位可以带来的信息。

考虑重新编码（若中间位为 $\texttt{1}$ 则交换左右的数）：

1、$\texttt{00} \rightarrow \texttt{010}$。

2、$\texttt{01} \rightarrow \texttt{001},\texttt{110}$。

3、$\texttt{10} \rightarrow \texttt{100},\texttt{011}$。

4、$\texttt{11} \rightarrow \texttt{101}$。

这个编码规则就相当优秀，$\texttt{01}$、$\texttt{10}$ 的两种编码的第一位和第三位都存在为 $\texttt{0}$ 或为 $\texttt{1}$ 的编码（例如 $\texttt{001}$ 和 $\texttt{110}$ 的首尾字符分别为 $(\texttt{0},\texttt{1})$ 和 $(\texttt{1},\texttt{0})$）。

也就是说，无论前后是什么数（如 $\texttt{00}$、$\texttt{11}$），都可以找到一个编码拦截，阻止出现三连相同数。

然后注意到相同连续的 $\texttt{00}$、$\texttt{01}$、$\texttt{10}$、$\texttt{11}$ 状态一定相同，可以缩在一起。

而且，$\texttt{01}$、$\texttt{10}$、$\texttt{0110}$ 都需要判断是否包含在 $\texttt{00}/\texttt{11}\ldots\texttt{00}/\texttt{11}$ 之中，若被包含则状态是唯一的，可以使用单调栈判断！

如果出现了 $\texttt{1001}$，它的可行编码有 $\texttt{100110}$、$\texttt{011001}$。

由于左右端点只有孤立的 $\texttt{0}$、$\texttt{1}$，选任意一种编码后，可以把其看作 $\texttt{0011}$、$\texttt{1100}$ 的编码，同理用单调栈处理。

下面是编码对照表：

::::info[编码对照表]
::cute-table{tuack}

| 原码 | 编码 1 | 编码 2 | 编码 3 | 编码 4 |
| :---: | :---: | :---: | :---: | :---: |
| $\texttt{00}$ | $\texttt{010}$ |  \ |  \ |  \ |
| $\texttt{01}$ | $\texttt{001}$ | $\texttt{110}$ | \  |\   |
| $\texttt{10}$ | $\texttt{100}$ | $\texttt{011}$ | \  |  \ |
| $\texttt{11}$ | $\texttt{101}$ | \  |  \ | \  |
| $\texttt{01}\ \texttt{10}$ | $\texttt{001}\ \texttt{100}$ | $\texttt{001}\ \texttt{011}$ | $\texttt{110}\ \texttt{100}$ | $\texttt{110}\ \texttt{011}$ |
| $\texttt{10}\ \texttt{01}$ | $\texttt{100}\ \texttt{110}$ | $\texttt{011}\ \texttt{001}$ |\   | \  |

::cute-table{tuack}
| 原码 | 编码 |
| :---: | :---: |
| $\texttt{00}\ \texttt{01}\ \texttt{00}$ | $\texttt{010}\ \texttt{110}\ \texttt{010}$ |
| $\texttt{00}\ \texttt{01}\ \texttt{11}$ | $\texttt{010}\ \texttt{110}\ \texttt{101}$ |
| $\texttt{11}\ \texttt{01}\ \texttt{00}$ | $\texttt{101}\ \texttt{001}\ \texttt{010}$ |
| $\texttt{11}\ \texttt{01}\ \texttt{11}$ | $\texttt{010}\ \texttt{110}\ \texttt{010}$ |
| 任意 $\texttt{10}$ 任意 | 和 $\texttt{01}$ 同理 |
| $\texttt{00}\ \texttt{01}\ \texttt{10}\ \texttt{00}$ | $\texttt{010}\ \texttt{110}\ \texttt{011}\ \texttt{010}$ |
| $\texttt{00}\ \texttt{01}\ \texttt{10}\ \texttt{11}$ | $\texttt{010}\ \texttt{110}\ \texttt{100}\ \texttt{101}$ |
| $\texttt{11}\ \texttt{01}\ \texttt{10}\ \texttt{00}$ | $\texttt{101}\ \texttt{001}\ \texttt{011}\ \texttt{010}$ |
| $\texttt{11}\ \texttt{01}\ \texttt{10}\ \texttt{11}$ | $\texttt{101}\ \texttt{001}\ \texttt{100}\ \texttt{101}$ |
::::

因为是下取整的 $\frac{3}{2}n$，所以当原码长度为奇数时，不改变第一位；当接受程序得到的编码串长度 $\text{len}$ 模 $3$ 余 $1$ 时，说明原码长度为奇数，同时固定第一个字符为答案第一个字符。

在编码的时候，可以将单个的 $\texttt{0}$、$\texttt{1}$ 看作 $\texttt{00}$、$\texttt{11}$。

为了方便，可以在原码的开头和结尾添加不存在的 $\texttt{00}$ 来借助单调栈得出答案。

::::success[AC-code]
```cpp
#include<bits/stdc++.h>
using namespace std;
string m[4][2] = {
	{"110","011"},
	{"110","100"},
	{"001","011"},
	{"001","100"}
};

void Alice() {
	int n;cin>>n;
	string s;cin>>s;
	vector<int> a;
	char _o_;
	vector<array<int,3> > b;
	vector<string> ans(n + 1);
	bool flag = false;
	if(n & 1) {
		flag = true;
		_o_ = s[0];
		if(s[0] == '1') {
			a.push_back(3);
		}else a.push_back(0);
		s.erase(s.begin());
	}else a.push_back(0);
	n = s.size();
	for(int i = 0;i<n;i += 2) {
		int k = (s[i] - '0') * 2 + (s[i + 1] - '0');
		a.push_back(k);
	}
	a.push_back(0);
	#ifdef debug
	cerr<<"! ";
	for(int i = 0;i<a.size();i++) cerr<<a[i]<<' ';
	cerr<<'\n';
	#endif
	for(int i = 0;i<a.size();i++) {
		int j = i + 1;
		while(j < a.size() && a[i] == a[j]) j++;
		if(!b.empty() && b.back()[0] == 2 && a[i] == 1) {
			auto [c,_i,_j] = b.back();
			b.pop_back();
			for(int k = _i;k < _j;k++) ans[k] = "100";
			for(int k = i;k<j;k++) ans[k] = "110";
			int op = 1 + ((b.front()[0] % 2) << 1);
			while(!b.empty()) {
				auto [_c,__i,__j] = b.back();
				b.pop_back();
				if(_c == 0) {
					for(int k = __i;k<__j;k++) 
						ans[k] = "010";
				}else if(_c == 3) {
					for(int k = __i;k<__j;k++)
						ans[k] = "101";
				}else {
					_c--;
					for(int k = __i;k<__j;k++)
						ans[k] = m[op][_c];
				}
			}
			b.push_back({0,0,0});
			i = j - 1;
			continue;
		}else if(a[i] == 3 && b.size() == 2){
			int op = 1 + ((b.front()[0] % 2) << 1);
			while(!b.empty()) {
				auto [_c,__i,__j] = b.back();
				b.pop_back();
				if(_c == 0) {
					for(int k = __i;k<__j;k++) 
						ans[k] = "010";
				}else if(_c == 3) {
					for(int k = __i;k<__j;k++)
						ans[k] = "101";
				}else {
					_c--;
					for(int k = __i;k<__j;k++)
						ans[k] = m[op][_c];
				}
			}
			b.clear();
		}else if(a[i] == 0 && b.size() == 2) {
			int op = 0 + ((b.front()[0] % 2) << 1);
			while(!b.empty()) {
				auto [_c,__i,__j] = b.back();
				b.pop_back();
				if(_c == 0) {
					for(int k = __i;k<__j;k++) 
						ans[k] = "010";
				}else if(_c == 3) {
					for(int k = __i;k<__j;k++)
						ans[k] = "101";
				}else {
					_c--;
					for(int k = __i;k<__j;k++)
						ans[k] = m[op][_c];
				}
			}
			b.clear();
		}else if(a[i] == 0 && b.size() == 3) {
			if(b.front()[0] == 3) {
				for(int j = b[0][1];j<b[0][2];j++) ans[j] = "101";
				for(int j = b[1][1];j<b[1][2];j++) ans[j] = "001";
				for(int j = b[2][1];j<b[2][2];j++) ans[j] = "011";
			}else {
				for(int j = b[0][1];j<b[0][2];j++) ans[j] = "010";
				for(int j = b[1][1];j<b[1][2];j++) ans[j] = "110";
				for(int j = b[2][1];j<b[2][2];j++) ans[j] = "011";
			}
			b.clear();
		}else if(a[i] == 3 && b.size() == 3) {
			if(b.front()[0] == 3) {
				for(int j = b[0][1];j<b[0][2];j++) ans[j] = "101";
				for(int j = b[1][1];j<b[1][2];j++) ans[j] = "001";
				for(int j = b[2][1];j<b[2][2];j++) ans[j] = "100";
			}else {
				for(int j = b[0][1];j<b[0][2];j++) ans[j] = "010";
				for(int j = b[1][1];j<b[1][2];j++) ans[j] = "110";
				for(int j = b[2][1];j<b[2][2];j++) ans[j] = "100";
			}
			b.clear();
		}else if((a[i] == 0 || a[i] == 3) && b.size() == 1) {
			if(b[0][0] == 0) 
				for(int j = b[0][1];j<b[0][2];j++) ans[j] = "010";
			else for(int j = b[0][1];j<b[0][2];j++) ans[j] = "101";
			b.clear();
		}
		b.push_back({a[i],i,j});
		i = j - 1;
	}
	while(!b.empty())  {
		if(b[0][0] == 0) 
				for(int j = b[0][1];j<b[0][2];j++) ans[j] = "010";
		else for(int j = b[0][1];j<b[0][2];j++) ans[j] = "101";
		b.clear();	
	}
	cout<<(a.size() - 2) * 3 + flag<<endl;
	if(flag) cout<<_o_;
	for(int i = 1;i<a.size() - 1;i++) cout<<ans[i];
	cout<<endl;
}

void Bob(){
	int m;cin>>m;
	string s,t;cin>>s;
	if(m % 3) {
		t.push_back(s[0]);
		for(int i = 1;i<m;i += 3) {
			array<char,3> p;
			for(int j = 1;j<=3;j++) {
				int k = i + j - 1;
				p[j - 1] = s[k];
			}
			if(p[0] == p[2]) {
				t.push_back(p[0]);
				t.push_back(p[2]);
			}else {
				if(p[1] - '0') swap(p[0],p[2]);
				t.push_back(p[0]);
				t.push_back(p[2]);
			}
		}
	}else {
		for(int i = 0;i<m;i += 3) {
			array<char,3> p;
			for(int j = 1;j<=3;j++) {
				int k = i + j - 1;
				p[j - 1] = s[k];
			}
			if(p[0] == p[2]) {
				t.push_back(p[0]);
				t.push_back(p[2]);
			}else {
				if(p[1] - '0') swap(p[0],p[2]);
				t.push_back(p[0]);
				t.push_back(p[2]);
			}
		}
	}
	cout<<t.size()<<endl;
	cout<<t<<endl;
}

void solve(int op) {
	if(op == 1) Alice();
	else Bob();
}

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	int T,r;cin>>T>>r;
	while(T--) solve(r);
 
	return 0;
}
```
::::
