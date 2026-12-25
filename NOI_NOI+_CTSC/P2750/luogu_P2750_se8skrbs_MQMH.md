感觉不知道电不电的题。

# 题意解释

单词合法规则为，一个串在搞成一个 $5 \times 5$ 的正方形后保证每行每列字母大小递增（这个比较明显），一个串的编号就是字典序小于等于它的合法串数量之和（就是字典序）。现在让你求出一个串的编号或者一个编号对应的串。

# 思路

发现可以用逼近法求出。

当要求串时，只要我们求出固定某几位的正方形有多少种可能，就可以求出这几位固定为某些字母的串的总数。所以只要从前往后枚举每一位可能的字母，就可以求出前缀固定的串的总数，之后就很简单了。

求编号同理，可以求出前缀小于给出串的串的个数，之后统计就行。

不难想到 $!25$ 的爆搜做法，便是可以通过顺序枚举字母然后枚举插入的位置。

观察后会发现如下性质：

1. 所有插入的字母肯定在插入时与已插入的字母构成联通块，也就是说它们是挨着的。这个比较好理解，因为是按顺序插入，所以如果插入一个不与之前插入的字母相邻，那么肯定是无解的。

2. 联通块一定是一个以方形左边为底的不升的阶梯型东西。如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/5novhzax.png)

观察后发现，如果不长阶梯型的话一定会有时刻导致无法插入满足要求的字母。又因为 `A` 一定在最左上角，所以会形成这样的东西。

3. 会发现一个对优化又巨大帮助的性质，就是不管之前的联通块怎样，只要它满足要求，那么它不会对后来填的字母产生任何影响，也就是说，**两个形状相同的合法联通块其之后能形成的正方形的方案数是相等的**。这点事实上十分容易发现。

于是，我们可以用记忆化搜索优化。

具体的，维护记忆化数组 $mp[nm1][nm2][nm3][nm4][nm5]$ 表示五行已填字母数为 $nm12345$ 的联通块之后可能形成的正方形个数。

于是就可以将算法优化为 $26^2 \times 5^5$ 的优秀东西。

代码有些实现细节，这里放一下。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
#define i8 __int128
#define jbmp mp[nm1][nm2][nm3][nm4][nm5]
void write1(ll x) {if (x < 0) putchar('-'), x = -x;if (x > 9) write1(x / 10);putchar(x % 10 + '0');}
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=26;
ll mp[6][6][6][6][6];
ll s[N];//记录某一位固定的单词 
inline bool check(ll x,ll ps){
	return (!s[ps])||(x==s[ps]);//注意这里判断固定的字母 
}
ll dfs(ll nm1,ll nm2,ll nm3,ll nm4,ll nm5,ll nm){
	if(nm>25)return 1;//满足要求记得退 
	if(jbmp)return jbmp;
	if(nm1<5&&check(nm,nm1+1))jbmp+=dfs(nm1+1,nm2,nm3,nm4,nm5,nm+1);
	if(nm2<nm1&&check(nm,nm2+6))jbmp+=dfs(nm1,nm2+1,nm3,nm4,nm5,nm+1);
	if(nm3<nm2&&check(nm,nm3+11))jbmp+=dfs(nm1,nm2,nm3+1,nm4,nm5,nm+1);
	if(nm4<nm3&&check(nm,nm4+16))jbmp+=dfs(nm1,nm2,nm3,nm4+1,nm5,nm+1);
	if(nm5<nm4&&check(nm,nm5+21))jbmp+=dfs(nm1,nm2,nm3,nm4,nm5+1,nm+1);
	return jbmp;
}
bool vis[N];//记录单词是否已固定 
void workn(){//求单词 
	ll num=read(),sm=0;
	for(ll i=1;i<=25;i++){
		for(s[i]=1;;s[i]++){
			if(vis[s[i]])continue;
			vis[s[i]]=1;
			memset(mp,0,sizeof mp);//qingkong 
			ll rs=dfs(0,0,0,0,0,1);
			if(sm+rs>=num)break;
			//这里的视线细节比较重要，因为当满足这个条件时，说明答案单词的前缀就是这个，因为这个前缀下的合法单词最大的编号已经超过这个单词了
			//注意这里的>=，因为如果是>的话再算当前位固定为该字母时之后会产生重合，像这样写就保证不会出现重合，所以答案直接累加 
			sm+=rs;
			vis[s[i]]=0;
		}
	}
	for(ll i=1;i<=25;i++)cout<<(char)(s[i]+'A'-1);//因为我从1开始编号的 
}
void workw(){
	string ss;cin>>ss;
	ss=' '+ss;
	ll as=1;
	for(ll i=1;i<=25;i++){
		for(s[i]=1;s[i]<ss[i]-'A'+1;s[i]++){
			if(vis[s[i]])continue;
			memset(mp,0,sizeof mp);
			as+=dfs(0,0,0,0,0,1);//同理 
		} 
		vis[ss[i]-'A'+1]=1;
	}
	cout<<as;
}
int main(){
	char c;cin>>c;
	if(c=='N')workn();
	else workw();
}
```

于是我必须再声明一点，:3c 就是神曲。
