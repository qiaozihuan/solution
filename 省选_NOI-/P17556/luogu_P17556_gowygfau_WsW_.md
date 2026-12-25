### 前言
这是出题人题解。  
本来是想出一个类似 [CSP-J 2025] 多边形 的背包放在基础赛，然后借鉴了 [CSP-J 2024] 小木棍 里面数字比大小的思想，最终搞出来这道题。

### 思路
人类如何比较两个数字大小？先比长短；后从高位向低位比较，直到某一位不同。这实际上就是比大小的充要条件。所以 $X<k$ 可得出：要么 $X$ 比 $k$ 短；否则从高位往低位依次比较，第一个不同的位上 $X$ 比 $k$ 小。  

记 $|k|$ 表示 $k$ 在十进制下的长度。

先解决第一部分，$X$ 比 $k$ 短。我们只关心每个数字的长度，不关心他们究竟是多少。记有 $t_i$ 个数字长度为 $i$；特别的是，记有 $t_0$ 为 $0$ 的个数。  
考虑 dp，设计 $f_{i}$ 表示一个长度为 $i$ 且无前导零的数字有多少种方案，易得 $f_i=\left[ i>1 \right]f_{i-1} t_0+\sum_{j=1}^{i} f_{i-j}t_j$。    
对 $1\le i<|k|$ 的 $f_i$ 求和即可。  

第二部分，从高位往低位依次比较，第一个不同的位上 $X$ 比 $k$ 小。  

将 $X$ 分成三段：
* 前面一段，与 $k$ 相同。
* 中间一段，某处小于 $k$。
* 后面一段，保证与 $k$ 长度相等的情况下任意即可。

发现前面、中间这两段都需要求 $k$ 的某段后缀与 $A_i$ 的最长公共前缀。这可以用很多方法解决，最经典的是扩展 kmp。  

考虑 dp，设计 $h_i$ 表示前 $i$ 位 $X$ 与 $k$ 相同有多少种方案，转移方程很简单不再赘述。  

对于后面一段，发现其与 $f_i$ 的意义很像，只是允许前导零出现。设计 $g_i$ 表示一个长度为 $i$ 的数字有多少种方案，易得 $g_i=g_{i-1} t_0+\sum_{j=1}^{i} g_{i-j}t_j$。  

若中间出现了某处小于 $k$，不妨设这一段区间为 $[l,r]$。则可以产生的方案数为 $h_{i-1}\times g_{|k|-r}$。  

将以上两部分结果加起来得出答案。  
时间复杂度为 $O\left( n|A|+n|k|+|k||A| \right)$。

---
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int p=998244353;
int n,len,l[2003],z[2003][12003];
string k;
string a[2003];
ll ans,f[10003]={1},ff[10003]={1},dp[10003]={1},cntl[1003];
int main(){
	cin>>n>>k;
	if(k=="0"){
		cout<<0;
		return 0;
	}
	len=k.length();
	for(int i=1;i<=n;i++){
		cin>>a[i];
		l[i]=a[i].length();
        if(a[i]!="0")cntl[l[i]]++;
        else cntl[0]++;
		string s=a[i]+"#"+k;
		int ln=s.length();
		for(int j=1,k=0;j<ln;j++){
			if(k+z[i][k]-1>j)z[i][j]=min(z[i][j-k],k+z[i][k]-j);
			while(j+z[i][j]<ln&&s[z[i][j]]==s[j+z[i][j]])z[i][j]++;
			if(k+z[i][k]<j+z[i][j])k=j;
		}
		for(int j=l[i]+1;j<ln;j++)z[i][j-l[i]-1]=z[i][j];
	}
    ans=cntl[0];
    for(int i=1;i<len;i++){
		ff[i]=ff[i-1]*cntl[0]%p;
        if(i>1)f[i]=f[i-1]*cntl[0]%p;
        for(int j=1;j<=min(i,1001);j++){
            (ff[i]+=ff[i-j]*cntl[j])%=p;
            (f[i]+=f[i-j]*cntl[j])%=p;
        }
        if(i<len)(ans+=f[i])%=p;
    }
	for(int i=0;i<len;i++){
		for(int j=1;j<=n;j++){
			if(i==0&&a[j]=="0")continue;
			if(z[j][i]==l[j]&&i+l[j]<=len)(dp[i+l[j]]+=dp[i])%=p;
			else if(dp[i]&&i+max(z[j][i],l[j]-1)<len&&a[j][z[j][i]]<k[i+z[j][i]]){
				(ans+=dp[i]*ff[len-i-l[j]])%=p;
			}
		}
	}
	cout<<ans;
	return 0;
}
```
