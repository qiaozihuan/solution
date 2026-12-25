揭秘如何只使用哈希创飞本题。~~虽然随便卡一卡应该就可以卡掉。~~

首先我们注意到本题就是要找两个串拼在一起后可能的 border 数量之和。注意 $i<j$。

推理一下即可分成以下三种情况，默认 A 串长度不大于 B 串长度。

+ border 完全在 A 串里，是 A 串的一个前缀，并且是 B 串的一个后缀，并且不跨过 A 串和 B 串的交界处。

+ border 完全包含 A 串并且跨过 A 串 B 串交界处，并且是 B 串的一个后缀。

+ border 完全包含 A 串并且完全包含 B 串，并且无论是前缀后缀都跨过了交界处。

::::success[第一种情况解法]
先预处理一个 $suf$ 表示所有串的所有后缀的哈希值集合，然后枚举从前往后枚举每个字符串作为 A 串，枚举 A 串的前缀，然后判断 $suf$ 里是否存在这个前缀的哈希值，有的话就加上。

注意要把自己作为 B 串后缀的贡献先减掉再进行计算。

这部分复杂度是 $O(n\log n)$ 的。
::::

::::success[第二种情况解法]
将 border 沿 A 串 B 串交界处划分成两半可知，这个 border 是由一个 A 串和一个 B 串的前缀组成的，由 border 性质可知这个 B 串的前缀也是一个 B 串的 border。

由经典结论，长度总和为 $s$ 的字符串，长度集合的大小量级最大为 $O(\sqrt s)$。所以我们考虑枚举每个串作为 B 串，然后根据上面的分析，我们枚举 B 串的每个后缀，判断它是不是一个 border，如果是，那就枚举目前所有的长度集合。

设我们当前已经枚举到的后缀为 $[j,len]$，其中 $len$ 为这个串的长度，那么我需要枚举先前出现过的所有串（就是已经被枚举过，作为 B 串计算过的串，把它们视作已知的 A 串）的长度集合 $t_i$，然后判断 $[j-t_i,j-1]$ 这一段字符串是否存在一个 A 串与其匹配。

最后枚举完某个串作为 B 串后将它作为 A 串的哈希值加入哈希表即可。

那么有人就要问了：主播主播你这样时间复杂度不是 $O(n\sqrt n \log n)$ 吗？我的评价是：用一些常数技巧，并且跑不满。

### 复杂度分析与剪枝

首先你发现你是顺次枚举串的，然后你又发现在你枚举前面的串时，有很多时候你的长度集合是远小于 $O(\sqrt n)$ 的。也就是说这个是最坏复杂度，跑不满。

其次你发现你在枚举长度集合的时候，你是已经定下来了一个 B 串后缀的，由于题目中说字符串长度集合是单调不降的，所以你可以在 B 串除开后缀以外的长度比当前枚举的长度小的时候直接终止枚举。

然后就是一些小技巧了，比如这个`map`，他的复杂度是和当前表内键值数量有关的，于是你可以对于每个长度单开一个`map`存，然后复杂度就会大幅降低。

实际表现和大常数 $O(n\log^2 n)$ 差不多了。

诶怎么[某个题](https://www.luogu.com.cn/problem/P14363)也可以用这种方法创飞啊。
::::

::::success[第三种情况解法]
条件等价于：

+ 存在 $k>1$ 使得存在长度为 $k$ 的 A 串后缀和 B 串前缀相等。

+ A 串除开这个后缀，剩下的部分是 A 串的一个 border。

+ B 串除开这个前缀，剩下的部分是一个 B 串的 border。

我们预处理每个串若能作为 B 串的所有 border，并把它除开 border 外的那一部分字符串的哈希值作为键值存下来。

形式化地，预处理 $mp_{key}$ 表示 B 串的前缀哈希值为 $key$ 的时候，除开前缀后面那部分作为 border 的可行 B 串有多少个。

然后我们枚举每个串作为 A 串，先把自己作为 B 串的 border 贡献减掉，然后枚举 A 串的所有前缀看一下是否能作为 A 串的一个 border，如果可以，那么你的 $k$ 就确定下来了，你的重合部分的哈希值也确定下来了，这时候前面的 $mp$ 就派上用场了，直接加上即可。

这部分时间复杂度是 $O(n\log n)$ 的。
::::

于是我们就创飞了这个题。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
const int N=1e6+10;
const ull base=1331;
ull p[N],ans=0;
vector<ull> pre[N];
map<ull,int> suf;//所有后缀的hash值 
ull n,len[N];
string s[N];
inline ull gethash(int l,int r,int x){
	return pre[x][r]-pre[x][l-1]*p[r-l+1];
}
void solve1(){//前缀均在A里 
	for(int i=1;i<=n;i++){
		for(int j=1;j<=len[i];j++)suf[gethash(j,len[i],i)]--;
		for(int j=1;j<=len[i];j++)ans+=suf[pre[i][j]];
	}
}
int st[N],top=0,cnt=0;//长度集合
bool vis[N]; 
map<ull,int> h[1500];
void solve2(){//后缀都在B里,前缀过了A
	ull hs=0; 
	for(int i=1;i<=n;i++){
		if(i>1){
			for(int j=len[i];j>=1;j--){
				if(gethash(j,len[i],i)==gethash(1,len[i]-j+1,i)){//是border 
					for(int k=1;k<=top;k++){
						if(j-1<st[k])break;
						hs=gethash(j-1-st[k]+1,j-1,i);
						if(h[k].count(hs))ans+=h[k][hs];
					} 
				}
			}
		}
		if(!vis[len[i]])st[++top]=len[i],vis[len[i]]=1;
		h[top][pre[i][len[i]]]++;
	}
}
map<ull,int> mp;//mp[key]:前i位hash值为key有多少个是border 
void solve3(){//前缀后缀都跨了AB 
	for(int i=1;i<=n;i++){
		for(int j=1;j<=len[i];j++){
			if(gethash(1,j,i)==gethash(len[i]-j+1,len[i],i)){
				mp[gethash(1,len[i]-j,i)]++;
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<len[i];j++){
			if(gethash(1,j,i)==gethash(len[i]-j+1,len[i],i)){
				mp[gethash(1,len[i]-j,i)]--;
			}
		}
		for(int j=len[i];j>=2;j--){
			if(gethash(1,j-1,i)==gethash(len[i]-(j-1)+1,len[i],i)){//是A的border
				ull hs=gethash(j,len[i],i);//有没有与后面重合的 
				if(mp.count(hs))ans+=mp[hs];
			}
		}
	}
	ans+=(n*(n-1)/2);//单独把两个拼成一个的贡献加上 
}
int main(){
//	freopen("1.in","r",stdin);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	p[0]=1;
	for(int i=1;i<=N-10;i++)p[i]=p[i-1]*base;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>s[i];
		len[i]=s[i].size();
		ull hs=0;
		pre[i].push_back(0);
		for(int j=0;j<len[i];j++){
			hs=hs*base+s[i][j]-'a'+1;
			pre[i].push_back(hs);
		}
		for(int j=len[i];j>=1;j--)suf[gethash(j,len[i],i)]++;//记录后缀hash值 
	}
	solve1();
//	cout<<"ans="<<ans<<"\n";
	solve2();
	solve3(); 
	cout<<ans<<"\n";
	return 0;
}
/*3
aa
abaa
ababaa*/
```

::::


主播因为场上认为可做的题分别是[这个](https://www.luogu.com.cn/problem/P17500)，[这个](https://www.luogu.com.cn/problem/P17499?contestId=357859)，[这个](https://www.luogu.com.cn/problem/P17493?contestId=357859)和[这个](https://www.luogu.com.cn/problem/P17504?contestId=357859)，于是被队友怒喷怎么只过了一个题。
