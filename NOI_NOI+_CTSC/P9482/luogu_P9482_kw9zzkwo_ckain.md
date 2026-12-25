### [P9482 [NOI2023] 字符串](https://www.luogu.com.cn/problem/P9482)
一组问题形如：查询以 $i$ 开头的子串数量，满足长度不超过 $r$ 并且子串的回文串字典序大于原来子串的字典序．

快速比较若干子串对的字典序貌似比较困难．我们可以将问题放宽一点，尝试比较一个后缀和若干前缀的反转的字典序．具体来说，我们将比较 $S[i:l]$ 和 $S[i+l:i+2l-1]^R$ 转化成比较 $S[i:n]$ 和 $S[1:i+2l-1]^R$．这样就有一些优势：

- 在多组比较中，其中的一个串是固定的 $S[i:n]$．
- 作比较的另一个串，也就是前缀的结束位置在奇数或偶数处形成了一个区间．

**注意到放宽后的问题其实并不与原问题等价．多统计的部分会在后面会进行说明．**

为了让问题形式变得更美观，我们考虑将 $S^R$ 拼接到 $S$ 的后面形成新串 $T=SS^R$．发现问题又变成了比较一个后缀和开始位置位于一个区间中的后缀的字典序关系．不妨看图：
![挂了么 QwQ](https://pic.imgdb.cn/item/64d57e431ddac507cc5a50cc.jpg)

发现比较 $A$ 和 $B$ 相当于比较 $A$ 和 $C$．

我们使用后缀数组求出每个后缀的排名，记作 $Rk$．一组询问 $(i,r)$ 相当于询问满足如下限制的后缀 $suf_p$ 数量：

- $p\in[2n-i-2r+2,2n-i]$
- $p\mod 2\equiv i$
- $Rk_p>Rk_i$

这是一个二维数点问题．离线可以使用树状数组解决．

---

那么现在来看将 **比较子串** 放宽为 **比较后缀** 会带来的多余贡献．

当 $S[i:i+l-1]$ 与 $S[i+l:i+2l-1]^R$ 完全相等的时候，这个位置是不能被统计到答案里去的．但由于我们比较的是后缀，可能就会存在 $Rk_{2n-i-2l+2}>Rk_i$ 然后被统计到的情况．我们需要将这类情况造成的贡献去掉．

出现这种情况的时候，有 $S[i:i+2l-1]$ 为回文串．那么我们要去掉的是一类以 $i$ 开头的回文前缀使得其可能被统计入答案．

直接做是不好做的．但是我们考虑对于回文中心相同的回文串，其对应的两个后缀比较结果是相同的．不妨看图：
![这张挂了么 QwQ](https://pic.imgdb.cn/item/64d5853e1ddac507cc669dee.jpg)

比较绿色回文串对应的两后缀（蓝色箭头）和比较红色回文串对应的两后缀（灰色箭头）本质上是在比较黄色箭头对应的两后缀．因为回文部分是相同的，我们直接跳过不比较也不会对比较结果产生影响．

那么可以这样做：预处理每个回文中心的极长回文半径（可以使用 manacher 或者 hash+二分，但听说好像暴力扩展也能过）．并在极长回文半径处检查，这个中心的回文串是否可以被统计入非法答案．对于一组询问需要减去的非法贡献就是位置在 $i$ 之后，并且极长回文半径可以达到 $i$ 的，可以被统计入非法答案的回文中心个数．这也是二维数点问题．

提供一份丑陋的代码：
```cpp
#include<bits/stdc++.h>
#define pii pair<int, int>
#define fr first
#define sc second
using namespace std;
inline int rd(void){
	int s=0, f=1; char c=getchar();
	while(c<'0' || c>'9') {if(c=='-') f=0; c=getchar();}
	while(c>='0' && c<='9') {s=s*10+c-'0'; c=getchar();}
	return f? s:-s;
}

const int N=2e5+5;

int c, T;

int n, q, ans[N];

char s[N];

int rk[N], sa[N], x[N], y[N], ct[N];

void get_rk(){
	int m='z';
	for(int i=1; i<=2*n; i++) ct[x[i]=s[i]]++;
	for(int i=2; i<=m; i++) ct[i]+=ct[i-1];
	for(int i=1; i<=2*n; i++) sa[ct[x[i]]--]=i;
	
	for(int sz=1; sz<=2*n; sz<<=1){
		int id=0;
		for(int i=2*n-sz+1; i<=2*n; i++) y[++id]=i;
		for(int i=1; i<=2*n; i++) if(sa[i]>sz) y[++id]=sa[i]-sz;
		for(int i=1; i<=m; i++) ct[i]=0;
		for(int i=1; i<=2*n; i++) ct[x[i]]++;
		for(int i=2; i<=m; i++) ct[i]+=ct[i-1];
		for(int i=2*n; i; i--) sa[ct[x[y[i]]]--]=y[i], y[i]=0;
		
		swap(x, y); x[sa[id=1]]=1;
		for(int i=2; i<=2*n; i++)
			x[sa[i]]=((y[sa[i]]==y[sa[i-1]] && y[sa[i]+sz]==y[sa[i-1]+sz])? id:++id);
		if(id==2*n) break;
		m=id;
	}
	for(int i=1; i<=2*n; i++) rk[sa[i]]=i;
}

int totc, ch[N], P[N];
void manacher(){
	ch[0]=-2, ch[totc=1]=-1;
	for(int i=1; i<=n; i++) ch[++totc]=s[i]-'a', ch[++totc]=-1;
	ch[++totc]=-3;
	
	for(int i=1, h=0, r=0; i<=totc; i++){
		P[i]=(i<=r? min(r-i+1, P[2*h-i]):1);
		while(ch[i-P[i]]==ch[i+P[i]]) P[i]++;
		if(i+P[i]-1>r) r=i+P[i]-1, h=i;
	}
}

struct Node{
	int rk_lim, Mod_type, delta, id;
};
vector<Node> act[N];

struct Node_Parlin{
	int touch, delta, id;
};
vector<Node_Parlin> actp[N];

struct Bit{
	int t[N];
	inline void reset(){
		memset(t, 0, sizeof(t));
	}
	inline void upd(int p, int d){
		for(; p<=2*n; p+=(p&-p)) t[p]+=d;
	}
	inline int q(int p){
		int re=0; for(; p; p-=(p&-p)) re+=t[p];
		return re;
	}
	inline int que(int l, int r){
		if(l>r) return 0;
		return q(r)-q(l-1);
	}
} bt[2];

void work(){
	//后缀扫描 
	for(int i=n+1; i<=2*n; i++){
		bt[i&1].upd(rk[i], 1);
		
		for(Node j:act[i]){
			ans[j.id]+=j.delta*bt[j.Mod_type].que(j.rk_lim+1, 2*n);
		}
	}
	
	bt[0].reset();
	//回文扫描 
	for(int i=1, ri; i<=n; i++){
		ri=(P[i*2+1]-1)/2;
		if(ri && rk[2*n-(i-ri)]>rk[i+ri]) bt[0].upd(i-ri+1, 1);
		
		for(Node_Parlin j:actp[i]){
			ans[j.id]+=j.delta*bt[0].que(1, j.touch);
		}
	}
	for(int i=1; i<=q; i++) printf("%d\n", ans[i]);
}

signed main(){
	c=rd(); T=rd();
	while(T--){
		n=rd(), q=rd();
		scanf("%s", s+1);
		for(int i=1; i<=n; i++) s[2*n-i+1]=s[i];
		
		get_rk();
		
		manacher();
		
		for(int i=1, sta, r; i<=q; i++){
			sta=rd(), r=rd();
			if(2*n-sta-2*r+1>n) act[2*n-sta-2*r+1].push_back({rk[sta], sta&1, -1, i});
			act[2*n-sta].push_back({rk[sta], sta&1, 1, i});
			
			if(sta>1) actp[sta-1].push_back({sta, 1, i});
			actp[sta+r-1].push_back({sta, -1, i});
		}
		
		work();
		
		//reset
		memset(ans, 0, sizeof(ans));
		memset(ct, 0, sizeof(ct));
		for(int i=1; i<=2*n; i++) act[i].clear(), actp[i].clear();
		bt[0].reset(), bt[1].reset();
		//
	}
	return 0;
}
/*
0 1
4 1
caaa
2 1
*/
```
