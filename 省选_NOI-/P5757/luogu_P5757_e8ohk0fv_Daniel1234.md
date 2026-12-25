# 思路

$dp_{i,0/1}$ 表示以 $i$ 结尾，动词或名词短语的长度和所需单词。

先预处理出所有 $l\sim r$ 组成动词短语和名词短语的最小单词数。

转移：枚举最后一个短语的长度，再枚举上一个短语的性质。

# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
bitset<65536>mp1[3], mp2[3], mp3[3];
string s;
short dong[5005][5005], ming[5005][5005];
pair<int, int> dp[5005][2];
void fu(pair<int, int> &x, pair<int, int> y){
	if(x.first > y.first){
		x = y;
	}else if(x.first == y.first && x.second > y.second){
		x = y;
	}
	return;
}
signed main(){
	cin >> n;
	for(int i = 1; i <= n; i++){
		cin >> s;
		char op = s[0];
		s = s.substr(2);
		int s1 = 0, s2 = 0, s3 = 0;
		for(int j = 0; j < s.size(); j++){
			s1 = s1 * 23 + s[j] - '0';
			s2 = s2 * 37 + s[j] - '0';
			s3 = s3 * 11 + s[j] - '0';
			s1 &= 65535;
			s2 &= 65535;
			s3 &= 65535;
		}
		if(op == 'a'){
			mp1[0][s1] = 1;
			mp2[0][s2] = 1;
			mp3[0][s3] = 1;
		}else if(op == 'n'){
			mp1[1][s1] = 1;
			mp2[1][s2] = 1;
			mp3[1][s3] = 1;
		}else{
			mp1[2][s1] = 1;
			mp2[2][s2] = 1;
			mp3[2][s3] = 1;
		}
	}
	cin >> s;
	int len = s.size() - 1;
	for(int i = 0; i < 5000; i++){
		for(int j = 0; j < 5000; j++){
			dong[i][j] = 1e4;
			ming[i][j] = 1e4;
		}
	}
	for(int le = 1; le <= len; le++){
		for(int l = 0; l + le - 1 < len; l++){
			int r = l + le - 1;
			int s1 = 0, s2 = 0, s3 = 0;
			for(int k = l; k <= min(r, l + 19); k++){
				s1 = s1 * 23 + s[k] - '0';
				s2 = s2 * 37 + s[k] - '0';
				s3 = s3 * 11 + s[k] - '0';
				s1 &= 65535;
				s2 &= 65535;
				s3 &= 65535;
				if(mp1[0][s1] && mp2[0][s2] && mp3[0][s3]){
					if(dong[k+1][r]<1e4)dong[l][r] = min(dong[l][r], (short)(dong[k+1][r] + 1));
					if(ming[k+1][r]<1e4)ming[l][r] = min(ming[l][r], (short)(ming[k+1][r] + 1));
				}
			}
			if(r - l + 1 <= 20){
				s1 = 0, s2 = 0, s3 = 0;
				for(int k = l; k <= r; k++){
					s1 = s1 * 23 + s[k] - '0';
					s2 = s2 * 37 + s[k] - '0';
					s3 = s3 * 11 + s[k] - '0';
					s1 &= 65535;
					s2 &= 65535;
					s3 &= 65535;
				}
				if(mp1[1][s1] && mp2[1][s2] && mp3[1][s3])ming[l][r] = 1;
				if(mp1[2][s1] && mp2[2][s2] && mp3[2][s3])dong[l][r] = 1;
			}
		}
	}
	for(int i = 0; i < len; i++){
		dp[i][0] = dp[i][1] = make_pair(1e4, 0);
		for(int j = 1; j <= i; j++){
			if(ming[i - j + 1][i] < 1e4)fu(dp[i][0], make_pair(dp[i - j][0].first + 1, dp[i - j][0].second + ming[i - j + 1][i]));
			if(ming[i - j + 1][i] < 1e4)fu(dp[i][0], make_pair(dp[i - j][1].first, dp[i - j][1].second + ming[i - j + 1][i]));
			if(dong[i - j + 1][i] < 1e4)fu(dp[i][1], make_pair(dp[i - j][0].first, dp[i - j][0].second + dong[i - j + 1][i]));
		}
		if(ming[0][i] < 1e4)fu(dp[i][0], make_pair(1, ming[0][i]));
		// cout << i << " " << dp[i][0].first << " " << dp[i][0].second << endl;
		// cout << i << " " << dp[i][1].first << " " << dp[i][1].second << endl;
	}
	fu(dp[len - 1][0], dp[len - 1][1]);
	cout << dp[len - 1][0].first << endl << dp[len - 1][0].second << endl;
	return 0;
}
```

一些小技巧：

1.哈希用 `map` 或者 `unordered_map` 会超时，所以可以尝试开数组，并将哈希模数调小，但这样又会导致重复率变高，所以可以开多个哈希数组，最后取最小值即可。

2.预处理数组开 `short`。
