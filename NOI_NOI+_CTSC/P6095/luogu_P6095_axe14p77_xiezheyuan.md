这是一篇混在 SA 题解中的一篇 SAM 题解。

## 简要题意

给出一个由 $1\sim 9$ 构成的长度为 $N$ 的环形字符串 $S$。你需要将它划分为 $K$ 段，每一段可以看成一个十进制数。你需要求出最大段的最小值。

$3\leq N\leq 10^5,2\leq K\leq N$

## 思路

这道题并不适合使用 SAM 完成。

二分+贪心过程比较平凡，请移步其他题解。我们重点讲一下和 SAM 有关的部分。

首先将我们构造字符串 $s=S+S$，也就是破环成链。

然后相当于我们需要对于每一个给定的 $L$，找出 $s$ 中所有长度为 $L$ 的子串进行排名。

大部分认为这是 SA 的专利，其实 SAM 也是可以做的。

我们将 $s$  翻转。将字典序变成“后缀字典序”，方便用 parent tree 描述。

我们对于每一个 endpos 等价类，求出一个 $l_i$ 表示这个等价类表示的子串可能的一个左端点。这是可以 $O(N)$ 求的。

然后在 parent tree 上 dfs，就可以求出每一个 endpos 的排名（类似跳 trans 那样贪心）。

然后你需要写一个树剖，把子串挂在 endpos 等价类上。

然后这道题就做完了。

## 代码

```cpp
#include <bits/stdc++.h>
#define link __ytxy_ak_ioi
#define CLR(x) memset(x, 0, sizeof(x))
using namespace std;

const int N = 1e6 + 5, M = 10;

int trans[N << 1][M], link[N << 1], len[N << 1], cur, tot, endps[N], siz[N];

void extend(int c, int cnt){
	int x=cur;cur=(++tot);len[cur]=len[x]+1;endps[cnt] = cur;siz[cur] = 1;
	for(;(~x)&&(!trans[x][c]);x=link[x]) trans[x][c] = cur;
	if(!(~x)){link[cur]=0;return;}
	int y=trans[x][c];
	if(len[y]==len[x]+1){link[cur]=y;return;}
	int u=(++tot),d=y;
	link[u]=link[y];link[d]=link[cur]=u;len[u]=len[x]+1;
	for(int i=0;i<9;i++) trans[u][i] = trans[d][i];
	for(;(~x)&&(trans[x][c]==y);x=link[x]) trans[x][c] = u;
}

int n, k;
string s, s1;
bool vis[N << 1];
int lft[N << 1], rnk[N], rktt;
int son[N << 1], rev[N << 1], seg[N << 1], top[N << 1], sgtt = 1, dep[N << 1];
vector<int> ptr[N << 1];
vector<int> zyb[N << 1];

void count_siz(int u){
	for(int v : ptr[u]){
		count_siz(v);
		siz[u] += siz[v];
	}
}

int dfs1(int u){
	int szt = 1, tmp = 0;
	son[u] = 0;
	for(int v : ptr[u]){
		dep[v] = dep[u] + 1;
		int szv = dfs1(v);
		szt += szv;
		if(tmp < szv){
			tmp = szv;
			son[u] = v;
		}
	}
	return szt;
}

void dfs2(int u){
	if(son[u]){
		top[son[u]] = top[u];
		seg[son[u]] = ++sgtt;
		rev[sgtt] = son[u];
		dfs2(son[u]);
	}
	for(int v : ptr[u]){
		if(son[u] == v) continue;
		top[v] = v;
		seg[v] = ++sgtt;
		rev[sgtt] = v;
		dfs2(v);
	}
}

int find(int l, int r){
	int u = endps[r];
	while(true){
//		cout << u << ' ';
		if(!top[u] || len[link[top[u]]] < (r - l + 1)){
			int L = seg[top[u]], R = seg[u], ans = 0;
			while(L <= R){
                int mid = (L + R) >> 1;
                if(len[link[rev[mid]]] < (r - l + 1)) L = mid + 1, ans = mid;
                else R = mid - 1;
			}
            L = ans;
			return rev[L];
		}
		u = link[top[u]];
	}
}

int length;

void dfs(int u){
	sort(ptr[u].begin(), ptr[u].end(), [&](int x, int y){
		return s1[lft[x] - 1] < s1[lft[y] - 1];
	});
	if(length <= len[u] && length > len[link[u]]){
		int rkt = rktt + 1;
		for(int i : zyb[u]){
			rnk[i] = rkt;
			rktt++;
		}
		return;
	}
	for(int v : ptr[u]) dfs(v); 
}


bool check(int x){
	for(int i=1;i<=length;i++){
		int now = 0;
		for(int j=1;j<=k;j++){
			int pos = (i + now - 1) % n + 1;
			if(rnk[pos] <= x) now += length;
			else now += (length - 1);
		}
		if(now >= n) return true;
	}
	return false;
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin >> n >> k >> s;length = n / k + (bool)(n % k);
	s1 = s + s;reverse(s1.begin(), s1.end());link[0] = -1;
	for(unsigned i=0;i<s1.size();i++){
	    extend(s1[i] - '0' - 1, i + 1);
	}
	for(int i=1;i<=n;i++){
		int LFT = 0;
		for(int j=endps[i];j;j=link[j]){
			LFT += (len[j] - len[link[j]]);
			lft[j] = LFT;
			if(vis[j]) break;
			vis[j] = true;
		}
	}
	for(int i=1;i<=tot;i++) ptr[link[i]].push_back(i);
	count_siz(0);
	seg[0] = dep[0] = 1;top[0] = len[0] = 0;
	dfs1(0);dfs2(0);
	for(int i=1;i<=n;i++){
		int revt = i + length - 1;
		if(revt > n) revt -= n;
		revt = n - revt + 1;
		int u = find(i, i + length - 1);
		zyb[u].push_back(revt);
	}
	dfs(0);
	int L = 1, R = n;
	while(L < R){
		int mid = (L + R) >> 1;
		if(check(mid)) R = mid;
		else L = mid + 1;
	}
	reverse(s1.begin(), s1.end());
	int fir = 0;
	for(int i=1;i<=n;i++){
		if(rnk[i] == L){
			fir = i;
			break;
		}
	}
	for(int i=0;i<length;i++) cout << s1[(fir + i - 1)];
	return 0;
}

```
