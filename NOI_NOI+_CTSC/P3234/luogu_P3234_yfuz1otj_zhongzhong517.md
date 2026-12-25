## 题意
给定 $N$ 个字符串，每个字符串由小写字母、数字、通配符组成，其中通配符可以表示任意一个字符串（包括空串），问能不能两两匹配。
## 思路
### $N$ 个字符串都没有通配符
这种情况非常简单，只需要判断每个字符串是否相等即可。
### $N$ 个字符串都有通配符
先说结论，将所有的字符串按第一个通配符前的字符串长度从小到大排序，判断第一个字符串第一个通配符前的字符串是否为所有字符串第一个通配符前的字符串的前缀，再按最后一个通配符后的字符串从小到大排序，判断第一个字符串最后一个通配符后的字符串是否为所有字符串最后一个通配符后的字符串的前缀，若两者都满足，则所有字符串两两匹配，否则不匹配。

原因很简单，通配符可以代表空串，所以除了第一个和最后一个，若还有，则留下一个即可。中间部分直接用通配符可以全部代替，但两边不行，所以只要判断两边。
### 其余情况
先判断所有不带通配符的字符串是否都相同，若都相同，取这个字符串为样本，其余串按通配符分割，若可以按顺序在样本中找到所有字符串，则可以匹配，否则不可匹配。
## 温馨提示
此题输入很大，最好关闭同步流或使用快读。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int base = 131;
struct node{
	string s;
	int sa, sb;
	vector<ull> h;
};
int t, n;
vector<ull> p;
vector<node> s;
bool cmp1(node a, node b){
	return a.sa < b.sa;
}
bool cmp2(node a, node b){
	return a.sb < b.sb;
}
ull get_hash(int x, int l, int r){
	return s[x].h[r] - s[x].h[l - 1] * p[r - l + 1];
}
int main(){
	cin.tie(0) -> sync_with_stdio(0);
	p.push_back(1);
	for(int i = 1; i <= 1e7; i++) p.push_back(p.back() * base);
	cin >> t;
	while(t--){
		s.clear();
		cin >> n;
		s.push_back({"", 0, 0});
		for(int i = 1; i <= n; i++){
			string tmp;
			cin >> tmp;
			node x;
			if(tmp.find('*') == string::npos) x = {tmp, 0, 0};
			else{
				string reverse_tmp = tmp;
				reverse(reverse_tmp.begin(), reverse_tmp.end());
				int pos1 = tmp.find('*'), pos2 = reverse_tmp.find('*');
				x = {tmp, pos1, pos2};
			}
			tmp = " " + tmp;
			vector<ull> v;
			v.push_back(0);
			for(int i = 1; i < tmp.size(); i++) v.push_back(v.back() * base + tmp[i]);
			x.h = v;
			s.push_back(x);
		}
		bool flag1 = 0, flag2 = 0;
		for(int i = 1; i <= n; i++){
			if(s[i].s.find('*') == string::npos) flag1 = 1;
			else flag2 = 1;
		}
		if(flag1 && !flag2){
			bool flag = 0;
			for(int i = 1; i < n; i++){
				if(s[i].s != s[i + 1].s){
					flag = 1;
					cout << "N\n";
					break;
				}
			}
			if(!flag) cout << "Y\n";
		}
		else if(!flag1 && flag2){
			sort(s.begin() + 1, s.end(), cmp1);
			bool flag = 0;
			for(int i = 2; i <= n; i++){
				ull x1 = get_hash(i - 1, 1, s[i - 1].sa), x2 = get_hash(i, 1, s[i - 1].sa);
				if(x1 != x2){
					flag = 1;
					cout << "N\n";
					break;
				}
			}
			if(flag) continue;
			sort(s.begin() + 1, s.end(), cmp2);
			for(int i = 2; i <= n; i++){
				ull x1 = get_hash(i - 1, s[i - 1].s.size() - s[i - 1].sb + 1, s[i - 1].s.size()), x2 = get_hash(i, s[i].s.size() - s[i - 1].sb + 1, s[i].s.size());
				if(x1 != x2){
					flag = 1;
					cout << "N\n";
					break;
				}
			}
			if(!flag) cout << "Y\n";
		}
		else{
			bool flag = 0;
			string tmp;
			int ans;
			for(int i = 1; i <= n; i++){
				if(s[i].s.find('*') == string::npos){
					ans = i;
					if(tmp == "") tmp = s[i].s;
					else if(tmp != s[i].s){
						if(!flag) cout << "N\n";
						flag = 1;
						break;
					}
				}
			}
			if(flag) continue;
			for(int i = 1; i <= n; i++){
				if(s[i].s.find('*') == string::npos) continue;
				vector<string> v;
				string temp;
				for(int j = 0; j < s[i].s.size(); j++){
					if(s[i].s[j] == '*'){
						if(temp != "") v.push_back(temp);
						temp = "";
					}
					else temp += s[i].s[j];
				}
				if(temp != "") v.push_back(temp);
				int pos = 0;
				for(auto j : v){
					ull hash_s = 0;
					for(int k = 0; k < j.size(); k++) hash_s = hash_s * base + j[k];
					while(pos + j.size() - 1 < s[ans].s.size() && get_hash(ans, pos + 1, pos + j.size()) != hash_s) pos++;
					if(pos + j.size() - 1 >= s[ans].s.size()){
						if(!flag) cout << "N\n";
						flag = 1;
						break;
					}
					pos = pos + j.size();
				}
                if(s[ans].s.size() >= s[i].sb){
                    ull x = get_hash(i, s[i].s.size() - s[i].sb + 1, s[i].s.size()), y = get_hash(ans, s[ans].s.size() - s[i].sb + 1, s[ans].s.size());
                    if(x != y){
                        if(!flag) cout << "N\n";
                        flag = 1;
                        break;
                    }
                }
			}
			if(!flag) cout << "Y\n";
		}
	}
	return 0;
}
```
