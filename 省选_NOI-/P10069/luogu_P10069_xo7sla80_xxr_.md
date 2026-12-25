看到这个题发现毫无头绪，然后发现 $|T|$ 很小，所以可以对 $T$ 串分类讨论。

显然有 $2 ^ 1 + 2 ^ 2 + 2 ^ 3 = 14$ 种情况，为了方便，我们默认 $T_0 = 0$，如果 $T_0 = 1$ 考虑翻转 $S,T$ 每一位对答案没有影响。
1. $|T| = 1$：
   - 若 $T = x,0\leq x\leq 1$ 且 $S$ 中存在 $x$ 则无解，否则有解且最小操作次数为 $0$。
2. $|T| = 2$：
   - 若 $T = 01$，则最少需要操作 $T$ 中含有 $01$ 作为子串的个数的次数，因为每次翻转不会影响其他的 $01$ 变成 $10$，我们可以通过构造出 $11111\cdots 0000$ 的形式。
   - 若 $T = 00$，则最少需要操作 $T$ 中含有 $00$ 作为子串的个数的次数，因为我们需要对每个相邻的 $0$ 给分隔开，一次操作最多分割开一对 $00$，同样是可以构造至下界的，我们考虑构造 $010101010\cdots 10$ 之类的串，需要注意的是，此时可能会存在无解，无解当且仅当 $cnt_1 \cdot2 + 1 < |S|$，也就是必须要有两个 $0$ 相邻。
3. $|T| = 3$：
   - 若 $T = 011$ 或 $T = 001$ 或 $T = 100$ 或 $T = 110$，其可以规约至 $T = 01$ 的情况，因为每次操作不会导致其他的本不合法的串合法，我们也可以构造出 $11111\cdots 0000$ 的形式，答案自然也是 $T$ 在 $S$ 中的出现次数。
   - 若 $T = 010$，此时我们发现自我翻转不会变化，而此时翻转一段区间不会改变超过 $2$ 个串满足本不合法现在合法，所以有答案的下界为 $T$ 在 $S$ 中的出现次数除以二下取整，这个下界是可以构造出来的，我们考虑从前往后找到 $T$ 在 $S$ 的出现位置，每次翻转当前最前面两个的第一个串的 $10$ 到第二个串的 $0$，容易证明这样操作后不会让原本合法的子串变得不合法，如果 $T$ 在 $S$ 中出现次数为奇数，考虑将最后一个串的 $0$ 和整个串的第一个 $1$ 翻转。
   - 若 $T = 000$，此时我们必须把相邻的连续的长度超过 $2$ 个的 $0$ 分割开，由于我们想要操作次数最小，自然想把它分割成长度为 $2$ 的串和长度为 $x - 2$ 的串，其中 $x$ 表示当前 $0$ 的连续段长度，我们先设刚开始所有长度为 $0$ 的连续段长度分别为 $L_1,L_2,\cdots L_k$，此时有一个观察是，一次操作可以把 $L_i \rightarrow L_i + k,L_j \rightarrow L_j - k,i\ne j\land L_j \ge k$，实际上这操作并不困难，比如我们现在有串：$00001000$，我们想让 $L_1 \rightarrow 3,L_2 \rightarrow 4$，我们只需要翻转第四、五个字符即可，类比到更加广泛的情况，我们只需要将 $L_i$ 将要变小的那一边最靠近的那个 $1$ 延伸 $k$ 个位置，然后和最靠近 $L_i$ 将要变大的那个 $1$ 翻转即可，这里可能说的比较抽象，需要手玩一下，此时由于我们要最小化操作次数，所以我们要尽可能让 $L_j \rightarrow L_j - 2$，如果没有 $L_i = 0$ 的就只能每次 $-1$，无解也是容易判断的。

综上，时间复杂度 $\mathcal O(n)$。
:::success[代码]
```cpp
#include <bits/stdc++.h>

constexpr int N = 2e5 + 5;

int cnt[3],x[N],Need[N],tot = 0,ton[3];

int main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	std::string s,t;
	std::cin >> s >> t;
	if(t[0] == '1'){
		for(unsigned i = 0; i < s.size(); ++ i){
			s[i] = ((s[i] - '0') ^ 1) + '0';
		}
		for(unsigned i = 0; i < t.size(); ++ i){
			t[i] = ((t[i] - '0') ^ 1) + '0';
		}
	}
	if(t.size() == 1){
		for(auto & v : s){
			if(v == t[0]){
				std::cout << -1 << '\n';
				return 0;
			}
		}
		std::cout << 0 << '\n';
		return 0;
	}
	if(t.size() == 2 && t[0] != t[1]){
		int ans = 0;
		for(unsigned i = 0; i < s.size() - 1; ++ i){
			if(s.substr(i,2) == t){
				++ ans;
			}
		}
		std::cout << ans << '\n';
		return 0;
	}
	if(t.size() == 2 && t[0] == t[1]){
		int ans = 0;
		for(auto & v : s) ++ cnt[v - '0'];
		// 00 的情况
		// 00001000
		if(cnt[1] * 2 + 1 < (int)s.size()){
			std::cout << -1 << '\n';
			return 0;
		}
		for(unsigned i = 0; i < s.size() - 1; ++ i){
			if(s.substr(i,2) == t){
				++ ans;
			}
		}
		std::cout << ans << '\n';
		return 0;
	}
	if(t[0] == t[2] && t[0] != t[1]){
		int ans = 0;
		for(int i = 0; i < (int)s.size() - 2; ++ i){
			if(s.substr(i,3) == t) ++ ans;
		}
		std::cout << (ans + 1) / 2 << '\n';
		return 0; 
	}
	if(t[0] != t[1] || t[0] != t[2] || t[1] != t[2]){
		int ans = 0;
		for(int i = 0; i < (int)s.size() - 2; ++ i){
			if(s.substr(i,3) == t) ++ ans;
		}
		std::cout << ans << '\n';
		return 0;
	}
	int idx = 0;
	for(auto & v : s){
		if(v == '1'){
			x[++ tot] = idx;
			idx = 0;
		}else{
			++ idx;
		}
	}
	x[++ tot] = idx;
	int have = 0,need = 0,ans = 0;
	for(int i = 1; i <= tot; ++ i){
		if(x[i] < 2) have += 2 - x[i],++ ton[2 - x[i]];
		else need += x[i] - 2,++ Need[x[i] - 2];
	}
	if(have < need){
		std::cout << -1 << '\n';
		return 0;
	}
	for(int i = s.size(); i >= 1; -- i){
		if(Need[i]){
			int j = i / 2,k = i - j * 2;
			if(i < 2){
				ans += Need[i]; break;
			}
			if(ton[2] >= j * Need[i]){
				ton[2] -= j * Need[i];
				ans += j * Need[i];
				Need[k] += Need[i];
				Need[i] = 0;
			}else{
				if(ton[2] >= Need[i]){
					ton[2] -= Need[i];
					Need[i - 2] += Need[i];
					ans += Need[i];
					Need[i] = 0;
				}else{
					Need[i - 2] += ton[2];
					Need[i - 1] += Need[i] - ton[2];
					ans += Need[i];
					ton[1] -= Need[i] - ton[2];
					Need[i] = 0;
					ton[2] = 0;
				}
			}
		}
	}
	std::cout << ans << '\n';
	return 0;
}
:::
