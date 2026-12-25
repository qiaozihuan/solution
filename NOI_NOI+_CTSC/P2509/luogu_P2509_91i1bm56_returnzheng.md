~~按题意模拟即可~~

显然，这是一道庞大的模拟题，而且思路简单代码复杂。

所以你可以直接一行一行处理，如果是 if 就递归。

:::success[tips]
1. 建议给判断某个字符串是不是某个语句，如以下代码中定义的 integer 是判断一个字符串是不是整数

2. 如果 if-else 中两边都赋值了某个变量（或者一边返回一边赋值），那么这个变量一定被赋值。

3. 如果 if-else 中两边都返回了，那么这个 if-else 后面的都被返回了。

4. 建议在递归中传 bitset，不要像刚开始写的我一样传 map，这会让你的代码变得像猪国杀一样。

5. 对于不可到达的 if，不用递归，但要记录层数，防止莫名其妙的结束当前的递归。

6. luogu 数据结尾有 `\r`

7. 如果自己赋值自己，那么这个变量在被自己赋值前可能是没赋值的（有点绕）

8. 仔细读题

9. PARAM 可以在 main 中处理，不用扔到递归里，比较麻烦。
:::

上代码，但又亿点点函数，不过都不复杂，重点看 dfs 吧，其他几乎都是判断是不是某个语句。

```cpp
#include <bits/stdc++.h>
using namespace std;
bool integer(string s){
	for (int i = 0; i < s.size(); i++){
		if (s[i] == '-' && i == 0){
			continue;
		}
		if ('0' <= s[i] && s[i] <= '9'){
			continue;
		}
		return false;
	}
	return true;
}
bool variable(string s){
	if (s.size() == 1 && s[0] >= 'A' && s[0] <= 'Z'){
		return true;
	}
	return false;
}
bool value(string s){
	return variable(s) || integer(s);
}
bool relation(string s){
	return s == ">" || s == "=" || s == "<";
}
bool oper(string s){
	return s == "+" || s == "-" || s == "*" || s == "/";
}
bool rvalue(string s){
	if (value(s)){
		return true;
	}
	stringstream ss;
	ss << s;
	string s1, s2;
	ss >> s1 >> s2;
	string s3;
	for (int i = s1.size() + s2.size() + 2; i < s.size(); i++){
		s3.push_back(s[i]);
	}
	return value(s1) && oper(s2) && rvalue(s3);
}
bool IF(string s){
	stringstream ss;
	ss << s;
	string s1, s2, s3, s4, s5;
	ss >> s1 >> s2 >> s3 >> s4 >> s5;
	return s1 == "IF" && variable(s2) && relation(s3) && rvalue(s4) && s5 == "THEN";
}
bool ELSE(string s){
	return s == "ELSE";
}
bool RETURN(string s){
	stringstream ss;
	ss << s;
	string s1, s2;
	ss >> s1 >> s2;
	return s1 == "RETURN" && value(s2);
}
bool assignment(string s){
	string c;
	for (int i = 0; i < s.size(); i++){
		if (s[i] == '='){
			if (value(c)){
				c.clear();
				for (int j = i + 2; j < s.size(); j++){
					c.push_back(s[j]);
				}
				if (rvalue(c)){
					return true;
				}
				else{
					return false;
				}
			}
		}
		if (s[i] == ' '){
			continue;
		}
		c.push_back(s[i]);
	}
	return false;
}
bool ENDIF(string s){
	stringstream ss;
	ss << s;
	string s1, s2;
	ss >> s1 >> s2;
	return s1 == "END" && s2 == "IF";
}
int tot = 1;
bitset<30> re;
vector<pair<int, char>> err;
bool get(string &s){
	bool al = (bool)getline(cin, s);
	if (s[s.size() - 1] == '\r'){
		s.resize(s.size() - 1);
	}
	return al;
}
bool dfs(bitset<30> m, int d = 1){
	int dd = d;
	bitset<30> mm = m;
	bitset<30> mmm;
	string sss;
	bool re1 = false;
	bool re2 = false;
	while (!cin.eof() && get(sss)){
		tot++;
		if (re1 == true){
			if (IF(sss)){
				dd++;
			}
			if (!(ELSE(sss) || ENDIF(sss)) || dd != d){
				if (ENDIF(sss)){
					dd--;
					continue;
				}
				if (ELSE(sss)){
					continue;
				}
				err.push_back({tot, '#'});
				continue;
			}
		}
		stringstream ss;
		ss << sss;
		if (assignment(sss)){
			string s1, s2;
			ss >> s1;
			ss >> s2;
			while (!ss.eof()){
				ss >> s2;
				if (variable(s2) && mm[s2[0] - 'A'] == false){
					err.push_back({tot, s2[0]});
				}
				if (!ss.eof()){
					ss >> s2;
				}
			}
			mm[s1[0] - 'A'] = true;
		}
		else if (IF(sss)){
			string s1, s2, s3, _;
			ss >> _ >> s1 >> s2 >> s3 >> _;
			if (variable(s1) && mm[s1[0] - 'A'] == false){
				err.push_back({tot, s1[0]});
			}
			stringstream ss3;
			ss3 << s3;
			while (!ss3.eof()){
				ss3 >> s3;
				if (variable(s3) && mm[s3[0] - 'A'] == false){
					err.push_back({tot, s3[0]});
				}
			}
			if (dfs(mm, d + 1)){
				re1 = true;
			}
			mm |= re;
		}
		else if (ELSE(sss)){
			if (re1 == true){
				mm.set();
			}
			re2 = re1;
			re1 = false;
			mmm = mm;
			mm = m;
		}
		else if (ENDIF(sss)){
			re = mm & mmm;
			return (re1 == true && re2 == true);
		}
		else if (RETURN(sss)){
			stringstream SS;
			SS << sss;
			string S;
			SS >> S >> S;
			if (variable(S) && mm[S[0] - 'A'] == false){
				err.push_back({tot, S[0]});
			}
			mm.set();
			re = mm & mmm;
			re1 = true;
		}
	}
	return (re1 == true && re2 == true);
}
int main(){
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(false);
	bitset<30> m;
	string sss;
	get(sss);
	stringstream ss;
	ss << sss;
	while (!ss.eof()){
		string s;
		ss >> s;
		if (s == "PARAM"){
			continue;
		}
		m[s[0] - 'A'] = true;
	}
	dfs(m);
	sort(err.begin(), err.end());
	for (int i = 0; i < err.size(); i++){
		if (i == 0 || err[i] != err[i - 1]){
			if (err[i].second == '#'){
				cout << "Line " << err[i].first << ": unreachable code\n";
				continue;
			}
			cout << "Line " << err[i].first << ": variable " << err[i].second << " might not have been initialized\n";
		}
	}
	return 0;
}
```
