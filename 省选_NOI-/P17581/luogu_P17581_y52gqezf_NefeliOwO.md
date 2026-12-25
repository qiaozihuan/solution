非常高质量的题目。  

先简述一下思路：横与纵分开考虑，横的部分使用 kmp 匹配，纵的部分使用 bitset 优化。  

横：预处理一下合法字符串所有出现位置以及每个位置的下一个的合法字符串的位置，而后枚举每个 $d$，二分找到横向每一层第一个合法字符串，判断它是否被完整显示，是则确认这个 $d$ 满足条件，反之继续。  

纵：需要使用到 bitset，将每个字母出现的所有位置用 bitset 存储在若干 ```ull``` 的整数数组块中，而后每次枚举宽度 $d$，如果横向已满足，直接退出，反之则往下依次查找每一个块。  
对于一个块，取目标字符串的首位作为起点，后续每个字符都对应位移了 $kd$ 的位置，将目标字符串的 bit 位移后取交，只要存在一个位置不为 $0$，说明存在一种合法的起点和对应的位移方案满足条件，记录答案即可。  

注意细节：  
1. 位移因为可能会跨块，需要将相邻两块分别位移后叠加。
2. 字符串末尾不足 $m$ 长度的非法起点要排除。

其余的看代码吧，代码有非常详细的~~呆瓜向~~主播自我攻略本题的思路，代码已经过 gpt 优化过，应该是比较好读的。  


```c++
#include<bits/stdc++.h>
#define endl "\n"
using namespace std;

vector<int> pos; // 横向出现的位置 
vector<bool> st; // 横向哪些位置出现 

const int INF = 1e9; // 注意不能取INT_MAX，否则会因为inf + m导致溢出成负数 

// --- kmp ---

vector<int> prefix(string s)
{
	int n = s.length();
	vector<int> pi(n,0);
	
	for(int i = 1;i<n;i++)
	{
		int j = pi[i - 1]; // 从i-1开始考虑 
		while(j > 0 && s[i] != s[j]) j = pi[j - 1]; 
		// j还可以退化的情况下，如果匹配失败就回退到以长度pi[j-1]为前缀的串的最后一个字符 
		if(s[i] == s[j]) j++; // 匹配当前的字符s[i] 
		pi[i] = j; // 把j赋值给pi 
	}
	
	return pi;
}

void kmp(string text,string pattern)
{
	pos.clear();
	
	auto pi = prefix(pattern); // 对于模式串求前缀函数，这样j可以在前缀字符串上跳 
	int n = text.length(),m = pattern.length();
	
	int j = 0; // j只代表长度，所以j无论怎么转移本质只落在pattern的长度内 
	for(int i = 0;i<n;i++)
	{
		while(j > 0 && text[i] != pattern[j])
			j = pi[j - 1]; // 失配，继续后退 
			
		if(text[i] == pattern[j]) j++;
		
		if(j == m)
		{
			pos.push_back(i - m + 1);
			j = pi[j - 1]; // 回退到完整匹配串的最长Border长度
		}
	}
	st.assign(n+1,0);
	for(int i = 0;i<pos.size();i++)
		st[pos[i]] = true;
}

// --- kmp ---

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	
	int T; cin >> T;
	while(T--)
	{
		int n,m; cin >> n >> m;
		string risk(n,'0');
		string text,pattern; cin >> text >> pattern;
		kmp(text,pattern);
		// 先处理横向
		if(!pos.empty()) // 横向为空就不用找了 
		{
			vector<int> nxt(n + 1,INF);
			for(int i = n - 1;i>=0;i--)
			{
			    nxt[i] = nxt[i + 1];
			    if(st[i]) nxt[i] = i;
			}
			// 从后往前反推，记录每个位置下一个匹配串（包括自己）的位置 
			for(int d = 1;d<=n;d++)
			{
				if(d >= pos[0] + m) // 行长超过第一个串的长度，那么无需后续处理 
				{
					risk[d-1] = '1';
					continue;
				}
			    for(int l = 0;l<n;l+=d)
			    {
			        if(nxt[l] + m <= min(l + d, n)) // 枚举行起点，找到行起点下一个串开头位置，判断行是否容纳完整串 
			        {
			            risk[d-1] = '1';
			            break;
			        }
			    }
			}
		}
		// 纵向
		
		int wid = (n + 63) / 64; // 分多少块
		vector<vector<unsigned long long>> bit(26,vector<unsigned long long>(wid + 1,0)); // 建立bit 
		
		for(int i = 0;i<n;i++)
		{
			int c = text[i] - 'a';
			bit[c][i / 64] |= ((unsigned long long)1 << (i % 64)); // 对应块的那一位变成1 
		}
		
		for(int d = 1;(n + d)/d>=m && d<=n;d++) // 纵向少于m即可不再考虑 
		{
			if(risk[d-1] == '1') continue; // 横向已成立
			
			int cnt = n - (m-1) * d; // 有多少起点是合法的
			int blocks = (cnt + 63) / 64; // 块数
			
			for(int i = 0;i<blocks;i++) // 对于块进行循环，每一个块64个位置同时判断 
			{
				unsigned long long now = bit[pattern[0] - 'a'][i]; // pattern的首字母 
				
				for(int j = 1;j<m;j++)
				{
					int delta = j * d; // 这一位需要位移多少
					int actual = i + delta / 64; // 位移目标的实际块位置
					int res = delta % 64; // 分于两个块，后一个块剩余多少位
					
					unsigned long long letter = bit[pattern[j] - 'a'][actual] >> res; 
					// 因为分别位于两个块，所以要先给前一块挪开后一块的位置 
					
					if(res) letter |= bit[pattern[j] - 'a'][actual + 1] << (64 - res);
					// 后一块 
					
					now &= letter; // 判断这个字符位移后是否匹配 
					
					if(!now) break; // 说明这个起点后续的字符有无法匹配的，退出 
				}
				
				int extra = cnt - i * 64; 
				if(extra < 64) now &= ((1ull << extra) - 1); // 排除不符合要求的起点，保留低位 
				
				if(now)
				{
					risk[d-1] = '1';
					break;
				}
			} 
		}
		
		cout << risk << endl;
	}
}
```
