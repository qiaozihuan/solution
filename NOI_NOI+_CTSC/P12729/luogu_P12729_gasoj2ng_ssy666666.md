后缀数组喵喵题。

## 前置知识

- 后缀数组
- LCP 定理，即：

$$\text{LCP}(sa[i], sa[j]) = \min_{k=i+1}^j height[k]$$

如果不会可以感性理解一下。其中 $\text{LCP}(sa[i],sa[j])$ 表示以 $sa[i]$ 开头的后缀与 $sa[j]$ 开头的后缀的最长公共前缀。

当然，你既然都会 LCP 定理了，你不可能不会求 LCP 吧。

## 正确做法

首先，对于 $A$ 串每个位置作为左端点，用单调栈维护一下哪些右端点是合法的，我们设左括号为 $+1$，右括号为 $-1$，设换完后前缀和为 $s$ ，那么对于左端点 $l$，一个右端点是合法的当且仅当：

$$\min_{i=l}^r s_i \ge s_{i-1},s_r=s_{l-1}$$

然后考虑题目中这个限制条件，我们可以把 $A$ 串和 $B$ 串拼起来，中间加一个别的字符，跑后缀数组，然后对于一个 $A$ 的后缀，与他的 LCP 最大的显然就是上一个出现的 $B$ 的后缀和下一个，设二者中较大值为 $L$，那么另一个条件就是：

$$r -l+1 \le L$$

那你把这两个条件拼起来即可。具体的，对于所有满足第一个条件的右端点，你需要取最大值，那二分一下即可。

## AC Code

```cpp
#include<bits/stdc++.h>
using namespace std ;
const int MAXN = 2e6 + 7 ;
const int MAXL = 21 ;
int n ;

string a , b ;

string c ;

int sa[MAXN] , rk[MAXN] , oldrk[MAXN] , cnt[MAXN] , r[MAXN] , last ;
void GetSA() {
	int n = c.size() ;
	
	for (int j = 1 ; j <= 128 ; j ++) {
		cnt[j] = 0 ;
	} 
	
	for (int i = 1 ; i <= n ; i ++) {
		rk[i] = c[i - 1] ;
		cnt[rk[i]] ++ ;
	}
	
	for (int i = 1 ; i <= 128 ; i ++) {
		cnt[i] += cnt[i - 1] ;
	}
	
	for (int i = n ; i >= 1 ; i --) {
		sa[cnt[rk[i]]--] = i ;
	}
	
	for (int j = 1 ; j <= n ; j ++) {
		oldrk[j] = rk[j] ;
	} 
	
	int now = 0 ;
	for (int i = 1 ; i <= n ; i ++) {
		if (oldrk[sa[i]] != oldrk[sa[i - 1]]) {
			now ++ ;
		}
		rk[sa[i]] = now ;
	}
	
	for (int i = 1 ; i <= n ; i *= 2) {
		last = 0 ;
		for (int j = n - i + 1 ; j <= n ; j ++) {
			r[++last] = j ;
		}
		
		for (int j = 1 ; j <= n ; j ++) {
			if (sa[j] <= i)	continue ;
			r[++last] = sa[j] - i ;
		}
		
		for (int j = 1 ; j <= n ; j ++) {
			cnt[j] = 0 ;
		} 
		for (int j = 1 ; j <= n ; j ++) {
			cnt[rk[r[j]]] ++ ;
		}
		
		for (int j = 1 ; j <= n ; j ++) {
			cnt[j] += cnt[j - 1] ;
		}
		
		for (int j = n ; j >= 1 ; j --) {
			sa[cnt[rk[r[j]]]--] = r[j] ;
		}
		
		for (int j = 1 ; j <= n ; j ++) {
			oldrk[j] = rk[j] ;
		} 
		
		for (int j = n + 1 ; j <= n + i ; j ++) {
			oldrk[j] = 0 ;
		}
		
		int now = 0 ;
		for (int j = 1 ; j <= n ; j ++) {
			if (oldrk[sa[j]] != oldrk[sa[j - 1]] or oldrk[sa[j] + i] != oldrk[sa[j - 1] + i]) {
				now ++ ;
			}
			rk[sa[j]] = now ;
		}
		
		if (now == n)	break ;
	}
	
	return ; 
}

int height[MAXN] ;
void GetHeight() {
	int now = 0 ;
	for (int i = 1 ; i <= c.size() ; i ++) {
		if (rk[i] == 1)	continue ;
		
		now = max(now - 1 , 0) ;
		
		while (c[i + now - 1] == c[sa[rk[i] - 1] + now - 1])	now ++ ;
		
		height[rk[i]] = now ;
	}
	
	return ;
}

int st[MAXL][MAXN] ;

int GetMi(int l , int r) {
	if (l == 0 or r == n + 1)	return 0 ;
	int g = __lg(r - l + 1) ;
	return min(st[g][l] , st[g][r - (1 << g) + 1]) ;
}

int d[MAXN] ;
int ed[MAXN] ;
vector<int> pos[MAXN] ;
void solve() {
	cin >> a >> b ;
	c = a + "#" + b ;
	n = c.size() ;
	
	int g = a.size() ;
	for (int i = 1 ; i <= 2 * n ; i ++) {
		sa[i] = rk[i] = 0 ;
		ed[i] = d[i] = 0 ;
		pos[i].clear() ;
	}
	
	for (int i = 1 ; i <= g ; i ++) {
		d[i] = d[i - 1] + (a[i - 1] == '(' ? 1 : -1) ;
		pos[d[i] + g].push_back(i) ;
	}
	
	stack<int> p ;
	for (int i = 1 ; i <= g ; i ++) {
		while (!p.empty() and d[p.top()] > d[i]) {
			ed[p.top() + 1] = i - 1 ;
			p.pop() ;
		}
		
		p.push(i - 1) ;
	}
	
	for (int i = 1 ; i <= g ; i ++) {
		if (!ed[i])	ed[i] = g ;
	}
	
	GetSA() ;
	
	GetHeight() ;
	
	for (int i = 1 ; i <= n ; i ++) {
		st[0][i] = height[i] ;
	}
	
	for (int i = 1 ; i < MAXL ; i ++) {
		for (int j = 1 ; j <= n - (1 << i) + 1 ; j ++) {
			st[i][j] = min(st[i - 1][j] , st[i - 1][j + (1 << (i - 1))]) ;
		}
	}
	
	int lst = 0 , nxt = 0 ;
	int ans = 0 ;
	for (int i = 1 ; i <= n ; i ++) { 
		int u = sa[i] ;
		if (u > g + 1 or !nxt) {
			lst = nxt ;
			nxt = n + 1 ;
			for (int j = i + 1 ; j <= n ; j ++) {
				if (sa[j] > g + 1) {
					nxt = j ;
					break ;
				}
			}
			
			if (u > g + 1)
				continue ;
		}
		
		if (a[u - 1] == ')')	continue ;
		
		int r , h ;
		if (lst != 0) {
			r = GetMi(lst + 1 , i) + u - 1 ;
			r = min(r , ed[u]) ;
			
			h = upper_bound(pos[d[u - 1] + g].begin() , pos[d[u - 1] + g].end() , r) - pos[d[u - 1] + g].begin() - 1 ;
			if (h >= 0)
				ans = max(ans , pos[d[u - 1] + g][h] - u + 1) ;
		}
		
		if (nxt != n + 1) {
			r = GetMi(i + 1 , nxt) + u - 1 ;
			r = min(r , ed[u]) ;
			
			h = upper_bound(pos[d[u - 1] + g].begin() , pos[d[u - 1] + g].end() , r) - pos[d[u - 1] + g].begin() - 1 ;
			if (h >= 0)
				ans = max(ans , pos[d[u - 1] + g][h] - u + 1) ;
		}
	}
	
	cout << ans << "\n" ;
}

signed main() {
	ios::sync_with_stdio(0) ;
	cin.tie(0) ;
	cout.tie(0) ;
	
	int t ;
	cin >> t ;
	while (t--) {
		solve() ;
	}
	
	return 0 ;
} 
```
