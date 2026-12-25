这个鬼畜的题目的数据范围是拿文件大小给的。。。

## [HNOI2014] 抄卡组

直接研究两个串能否匹配。

介于两个 `*` 中间的部分位置是不确定的，但是开头结尾都是确定的。

对于两个串，如果它们开头或者结尾的部分直接指向矛盾，那么一定不行。

然后分析一下：

#### 1.有串没有 `*`
如果有串没有 `*`，那么一定就是答案串，拿这个串和所有其他串匹配即可。

具体来说，由于前后缀的问题已经去掉了，多余的就都可以扔到最后一个 `*`。因此我们可以贪心地拿答案串的一个前缀匹配尽可能多的字符。

假设看到了第 $i$ 位，匹配到了第 $j$ 个 `*` 的后面，那么就尝试匹配第 $j$ 个 `*` 和第 $j+1$ 个 `*` 之间的部分。如果可以，那么 $j$ 就 $+1$，**并且把这个位置标记为用过了**，之后不能使用它。

最后的判定条件是是否匹配到了最后一个 `*` 的右边。

这可以使用哈希或者 KMP 来实现，但是 KMP 比较晕，因此我使用的是哈希。

最后注意：两个串都没有 `*` 要特判，否则会被这玩意 hack：

```
1
2
aaabbbcccaaabbb
aaabbb
```

但是数据里面没有~~~

#### 2.所有串都有 `*`
如果这两个串都有 `*`，那么设都是 `A*...*B` 的样式，`A` 和 `B` 都是指一个串，那么有它们的 `A` 和 `B` 能够匹配。那么把 `A` 和 `B` 多余的部分全丢进 `*` 里，里面的部分依次拼接就行了。

对于多个串，有相似的构造方式。首先把共同的前后缀放上，这样都都是 `*` 开头 `*` 结尾的了，顺次拼接即可。直接输出 `Y` 即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
ll t,n,qzlen,hzlen,reslen,cnt[500005];
string s[500005],res;
ll qz[5000005],hz[5000005],ptlen[5000005];
ull hs[5000005],qp[5000005],reshs[5000005];
bool getqhz() 
{
	qzlen=0,hzlen=0;
	for(int i=1;i<=n;i++)
	{
		ll len=s[i].length();
		for(int j=1;j<=len;j++)
		{
			if(s[i][j-1]=='*') break;
			if(qzlen>=j&&qz[j]!=s[i][j-1]-'a'+1){printf("N\n");return false;}
			if(qzlen<j) qz[j]=s[i][j-1]-'a'+1,qzlen=j;
		}
	}
	for(int i=1;i<=n;i++)
	{
		ll len=s[i].length();
		for(int j=1;j<=len;j++)
		{
			if(s[i][len-j]=='*') break;
			if(hzlen>=j&&hz[j]!=s[i][len-j]-'a'+1){printf("N\n");return false;}
			if(hzlen<j) hz[j]=s[i][len-j]-'a'+1,hzlen=j;
		}
	}
	return true;
}
bool cmp(ll x)
{
	ll v=1;
	for(int i=1;i<=s[x].length()+2;i++) hs[i]=0,ptlen[i]=0; 
	for(int i=0;i<s[x].length();i++)
	{
		if(s[x][i]=='*') v++;
		else hs[v]=hs[v]*823+(s[x][i]-'a'+15),ptlen[v]++;
	}
	ll vv=1,lst=0;
	for(ll i=1;i<=reslen;i++)
		while(vv<=v&&i-lst>=ptlen[vv]&&reshs[i]-reshs[i-ptlen[vv]]*qp[ptlen[vv]]==hs[vv]) vv++,lst=i;
	return vv==v+1;
}
void solve()
{
	cin>>n;
	for(int i=1;i<=n;i++) cin>>s[i];
	if(!getqhz()) return;
	for(int i=1;i<=n;i++) cnt[i]=0;
	for(int i=1;i<=n;i++)
		for(int j=0;j<s[i].length();j++)
			if(s[i][j]=='*') cnt[i]++;
	ll tg=false;
	for(int i=1;i<=n;i++)
		if(!cnt[i])
		{
			if(!tg) res=s[i]; 
			else if(res!=s[i]){printf("N\n");return;}
			tg=true;
		}
	if(!tg){printf("Y\n");return;}
	reslen=res.length();
	for(int i=1;i<=reslen;i++) reshs[i]=reshs[i-1]*823+(res[i-1]-'a'+15);
	for(int i=1;i<=n;i++)
		if(!cmp(i)){printf("N\n");return;}
	printf("Y\n");
}
int main()
{
	qp[0]=1;
	for(ll i=1;i<=2000000;i++) qp[i]=qp[i-1]*823; 
	cin>>t;
	while(t--) solve();
	return 0;
}
```

注: 10MB=10485760B，也就是这么多字符，因此输入量不会很大。
