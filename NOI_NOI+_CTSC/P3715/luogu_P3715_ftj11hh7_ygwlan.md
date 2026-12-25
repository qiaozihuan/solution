### 前言
笑点解析，集训练的，我做紫，真的假的。   
笑点解析，竟然还能写题解。我写紫题题解，真的假的。  
笑点解析，不是我猜 AC 自动机上矩阵快速幂真猜对了，真的假的。
## 做法
:::warning{open}
注意到这是我集训练的。所以只讲做法不讲思路。因为我不会。

:::
先考虑暴力。嗯对就是 dp。  
我们跑**忌讳词语**的 AC 自动机。  
我们定义 $dp_{i,j}$ 为填完了前 $i$ 个字符且目前**字典树**位于 $j$ 的方案数。   
不难发现转移就是我从某一个**字典树位置** $k$ 通过 $bas_i$（**基本词汇**）的字符串跳跃跳到了 $j$ 这个**字典树位置**。  
设可以跳到 $j$ 的 $k$ 的集合为有 $m$ 个，对应的基本词汇的长度为 $f$。  
转移就是 $dp_{i,j}=\sum_{1\le d\le m} dp_{i-f_d,k}$。  
人话就是我们从挖去这个字符串，即 $i-f_d$ 处转移。   
那么如果 $j$ 跳的过程中跳到了禁忌词汇的末尾或有可能访问到禁忌词汇，那么就直接不转移。  
我们可以一直跳 fail 指针，如果跳到禁忌词汇的末尾，那么这个点就不能访问。  
当然了你可以使用 AC 自动机板子题的思路，拓扑排序。  
一定要注意上面的跳 fail 指针，我写暴力的时候就没用到就炸了。   
我很懒，写的 $O(|bas|^2)$ 暴力跳 fail 指针。  
复杂度是 $O(nl\sum|bas|)$ 的。  
因此 $60$ 分到手。  

---
考虑优化。  
不难发现从哪里转移出来是可以预处理的。  
而发现 $l$ 很大。  
这里就不觉得想起矩阵快速幂。   
不难发现是符合矩阵快速幂的性质的。  
因为 $dp_{i,j}=\sum w_{a,b} dp_{a,b}$ 状物，即加法运算并且转移固定权值固定是可以推出矩阵快速幂的式子的。  
好吧考虑式子。  
注意到基础词汇的长度不超过二，因此 $dp$ 的转移是只能从 $i-1$ 或 $i-2$ 处转移的。  
我们可以写出这样的初始形态矩阵。  
我们设字典树大小为 $q$。
$$
\begin{bmatrix}
dp_{i-1,0}&dp_{i-1,1}&\cdots &dp_{i-1,q} &dp_{i-2,0} &dp_{i-2,1}&\cdots &dp_{i-2,q}
\end{bmatrix}
$$
我们想要得出的矩阵：  
$$
\begin{bmatrix}
dp_{i,0}&dp_{i,1}&\cdots &dp_{i,q} &dp_{i-1,0} &dp_{i-1,1}&\cdots &dp_{i-1,q}
\end{bmatrix}
$$
因此我们需要一个 $(2q+2)\times (2q+2)$ 的矩阵。  
设该矩阵为 $P$。  
则对于每一个能跳到 $j$ 的 $k$，如果是从一个字符跳过去的，那么 $p_{j,k}=1$，如果从两个字符跳过去的，那么 $p_{j+cnt,k}=1$。  
然后对于 $0\le j \le cnt$，因为我们还得转移 $dp_{i-1}$ 的，所以 $p_{j,j+cnt}=1$。  
然后这么一坨式子弄完了。  
我们还需要乘上**最初始**，$i=0$ 的矩阵。  
$$\begin{bmatrix}
1&0&\cdots&0
\end{bmatrix}
$$
一个 $1\times (2q+2)$ 的矩阵，设为 $S$。  
设 $R=S\times P^l$。  
答案就是 $\sum r_{0,i}(0\le i \le cnt)$。
:::warning[写代码时容易犯错的点]{open}
注意矩阵的时候一定要注意有可能有多种字符串使得 $k$ 跳到 $j$。  
此时一定要用加而不是直接赋值。  
一定。要不是我老师帮我看了看我早就一个紫题调一天了。
:::
哦对说点闲话，有人可能回想为什么要有字符串长度的限制。   
我们考虑它的“正解”，我们需要建立 $(\max |bas| \cdot q)\times (\max |bas| \cdot q)$ 的矩阵。   
一次乘法是 $O((\max|bas| \cdot q)^3)$ 的时间复杂度。  
不难发现限制是很有必要的。  
而且如果缺了限制，那么更一般化，真的很吃细节。  
然后没了。
## 代码
写了些注释。
```cpp
#include <bits/stdc++.h>
#define SACRIFICING using
#define THE namespace
#define ROOK std
SACRIFICING THE ROOK;
typedef long long ll;
int n,m,k;
struct node{
	int son[26];
    int bd;
}tr[100009];
vector<int>ban[100009];
int cnt=0;
int fail[100009];
queue<int>q;
void failsd(){
    //构建fail指针
	for(int i=0;i<26;i++){
		if(tr[0].son[i]){
			q.push(tr[0].son[i]);
		}
	}
	while(!q.empty()){
		int cur=q.front();
		q.pop();
		for(int i=0;i<26;i++){
			if(tr[cur].son[i]){
				q.push(tr[cur].son[i]);
				fail[tr[cur].son[i]]=tr[fail[cur]].son[i];
			}
			else{
				tr[cur].son[i]=tr[fail[cur]].son[i];
			}
		} 
	}
}
ll dp[1009][1009];
const ll mod=1e9+7;
int lent[1000009];
string ss[109];
struct M{
	ll a[209][209],n,m;
	M(){
		memset(a,0,sizeof(a));
	}
};
M mul(M a,M b){
  //矩阵乘法
	M res;
	res.n=a.n;
	res.m=b.m;
	for(int i=1;i<=a.n;i++){
		for(int j=1;j<=res.m;j++){
			for(int k=1;k<=b.n;k++){
				res.a[i][j]+=a.a[i][k]*b.a[k][j]%mod;
				res.a[i][j]%=mod;
			}
		}
	}
	return res;
}
M qpow(M a,ll b){
  //矩阵快速幂
	M res=a;
	b--;
	while(b){
		if(b&1){
			res=mul(res,a);
		}
		a=mul(a,a);
		b>>=1;
	}
	return res;
}
int main(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s;
		lent[i]=s.size();
        ss[i]=s;
	}
	for(int i=1;i<=m;i++){
		string s;
		cin>>s;
		int cur=0;
		for(char c:s){
            if(!tr[cur].son[c-'a']){
				tr[cur].son[c-'a']=++cnt;
			}
			cur=tr[cur].son[c-'a'];
		}
        tr[cur].bd=1;
	}
    failsd();
    dp[0][0]=1;
    for(int i=1;i<=cnt;i++){
        int j=i;
        while(j){
            tr[i].bd|=tr[j].bd;
            j=fail[j];
            //暴力跳fail指针
        }
    }
    if(k>=109){
    	M a;
    	a.n=2*cnt+2;
    	a.m=2*cnt+2;
      //注意下方全是1-based
    	for(int i=0;i<=cnt;i++){
    		a.a[i+1][cnt+i+2]=1;
        //对于i-1的转移
      }
    	for(int j=0;j<=cnt;j++){
      	  for(int k=1;k<=n;k++){
	            int cur=j;
            	bool f=0;
	            for(char c:ss[k]){
	                cur=tr[cur].son[c-'a'];
	                if(tr[cur].bd==1){
	                    f=1;
	                    break;
	                }
	            }
              //lent那个是一点小巧思
              //省点码量但不多
	            a.a[j+(lent[k]-1)*(cnt+1)+1][cur+1]+=!f;
              //注意加号
	        }
	    }
	    a=qpow(a,k);
	    M base;
	    base.n=1;
	    base.m=cnt*2+2;
	    base.a[1][1]=1;
	    base=mul(base,a);
      //最初始的矩阵
	    ll ans=0;
	    for(int i=1;i<=cnt+1;i++){
	    	ans+=base.a[1][i];
        //答案就是我能跳到所有位置的方案之和
	    	ans%=mod;
		} 
		cout<<ans;
	    return 0;
	}
	for(int i=1;i<=k;i++){
		for(int j=0;j<=cnt;j++){
            for(int k=1;k<=n;k++){
                if(lent[k]>i)continue;
                int cur=j;
                bool f=0;
                for(char c:ss[k]){
                    cur=tr[cur].son[c-'a'];
                    if(tr[cur].bd==1){
                        f=1;
                        break;
                    }
                }
                //暴力
                if(f)continue;
                dp[i][cur]+=dp[i-lent[k]][j];
                dp[i][cur]%=mod;
            }
        }
	}
    ll ans=0;
    for(int i=0;i<=cnt;i++){
        ans+=dp[k][i];
        ans%=mod;
    }
    cout<<ans;
	return 0;
}
```
### 后记
啊。在 7 月 23 日写的。  
第一篇紫题题解。  
NOI 刚结束。   
朋友在庆祝 NOI 获得金银牌，我在被 AC 自动机上矩阵快速幂创飞，我们都有光明的未来。  
不过犇犇有一点压抑。安抚了一个人，并成功拽回来了。  
（后记：没拽回来。）  
（后后记：在最坏的一种情况中选择了最好的一种情况。）   
但是。  
> 如果命运扼住了你的喉咙，那你就挠它的胳肢窝。

嘻嘻。   

---
啊啊还有。跟同市的两位新高一某重点中学学长聊天。最近我妈的激进态度直接让我吓哭，但是这不是我所期望的吗。严肃发现人生的容错率很高。总之未必不是我人生轨迹进行改变的一天。 

---
你已经在洛谷连续打卡了 314 天。    
314 不仅意味着【】，其实还对我来说意味着【】。  
希望管理看见说那么多废话不要不通过啊 qwq。
