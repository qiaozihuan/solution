>温馨提示，本题解并介绍的是一种比较玄学的卡常做法，虽然复杂度正确，但常数巨大，在评测机是老爷机且不允许吸氧时容易超时，想学常数更小且不用卡常的做法的同学请移步其他题解。
## 题目大意
给你一个字符串 $S$，定义如下：

+ $AB$ 表示将字符串 $B$ 接到字符串 $A$ 后面；

+ $(A)^{i}$ 表示将字符串 $A$ 重复 $i$ 遍。

求使得 $(AB)^{i}C = S$ 的方案数，使得 $A$ 中出现奇数次的字母个数不超过 $C$ 中出现奇数次的字母个数。
## 思路
对于第二个要求，我们只需要对字符串进行前缀和和后缀和进行判断即可。

而对于第一个要求，我们需要枚举循环的次数与长度并用哈希判断是否与前面的形成循环。

而对于上面两个要求，相信前、后缀和大家都会，除此之外，我们发现了三个问题：如何常数复杂度判断？如何优化？取模运算耗时长难进行大规模的哈希怎么办？

对于判断，我们可以先预处理出每一位对应的哈希值，我们设前 $i$ 位的哈希值为 $h_{i}$，第 $i$ 位的权值为 $p_{i}$，容易发现，前 $i$ 位的哈希值 $h1$ 为 $h_{i}$，~~废话对吧~~，第 $i+1$ 位到第 $i+k$ 位哈希值 $h2$ 为 $h_{(k+1)*i}-h_{k*i}*p_{i}$，当 $h1$ 与 $h2$ 相等时，循环就出现了，不止是 $1$ 到 $i$，其他的也同理。

为了节省时间，我们可以使用 unsigned 的自然溢出代替取模，而模数我们就选择比 $26$ 大一点的 $31$，这样在避免发生哈希冲突的前提下还能降低常数，一举两得。

对于优化，我们可以在发现有满足条件的循环时，对下一位进行提前处理，比如你发现 `AB` 能够循环 $k$ 次，那么 `ABAB` 就只能循环 $\lfloor \frac{k}{2} \rfloor$ 次。

然后……这题就做完了，思路简单，码量小，且不用 KMP，~~才不是因为我不会呢~~。
## 代码
~~~cpp
#include<bits/stdc++.h>
#define int unsigned long long
using namespace std;
const int N=(1<<20)+5;
int suma[N],sumb[N],t[27],flag[N<<1],cnt[27],h[N],p[N];
signed main(){
//	freopen("string.in","r",stdin);
//	freopen("string.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	p[0]=1;
	for(register int i=1;i<N;i++)p[i]=p[i-1]*29;
	int n,ans=0,T;
	cin>>T;
	while(T--){
		string s;
		cin>>s;
		n=s.size(),s=" "+s,suma[0]=h[0]=ans=0,sumb[n+1]=0;
		for(register int i=0;i<27;i++)t[i]=cnt[i]=0;
		for(register int i=1;i<=n;i++)h[i]=h[i-1]*29+s[i]-'a'+1,flag[i]=0;
		for(register int i=n;i>0;--i){
			++cnt[s[i]-'a'];
			if(cnt[s[i]-'a']&1)sumb[i]=sumb[i+1]+1;
			else sumb[i]=sumb[i+1]-1;
		}
		for(register int i=0;i<26;i++)cnt[i]=0;
		for(register int i=1;i<n;i++){
			int k=1;
			if(i>1){
				if(flag[i])k=flag[i],flag[i*2]=k/2;//呐呐呐，优化在这
				else{
					while((k+1)*i<n&&h[(k+1)*i]-h[k*i]*p[i]==h[i])k++;
					flag[i]=k,flag[i*2]=k/2; 
				}
				for(register int j=1;j<=k;j++)ans+=t[sumb[j*i+1]];
			}
			cnt[s[i]-'a']++;
			if((cnt[s[i]-'a']&1))suma[i]=suma[i-1]+1;
			else suma[i]=suma[i-1]-1;
			for(register int j=0;j<27;j++)if(suma[i]<=j)t[j]++;
		} 
		cout<<ans<<"\n";
	}
}
~~~
