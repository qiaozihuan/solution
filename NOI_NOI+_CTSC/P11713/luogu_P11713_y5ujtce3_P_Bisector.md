拆贡献题。

Purslane 认为“显然”可以将 $S$ 替换为 $S$ 的线性基。我们来感性理解一下。我们考虑一个线性基 $T$，通过 $T$ 中元素互相异或可以得到的数的全集为 $T'$。首先易证 $T'$ 中所有元素出现的概率均为 $\frac{1}{card(T')}$（ $card(S)$ 为集合 $S$ 中的元素个数）。原因为各个数字有且仅有一种表示方案。往 $T$ 新加入一个数 $x$ 满足 $x\in T'$。这个时候我们定义 $T''=\{a|a\in T'$ 或 $a \oplus x \in T'\}$（$\oplus$ 表示按位异或），但是我们发现显然有 $T'=T''$ 且 $T'$ 中各个元素出现的概率仍然不变。既然添加一个满足，添加若干个都满足，故得证。

对于 $k$ 次方这个条件，若干大佬提醒我考虑组合意义，然而蒟蒻太菜了，并不会，然后发现可以直接拆贡献。我们考虑，假设一个数可以拆成 $l$ 个 $2$ 的次幂的和，它的 $k$ 次方就是它的这些为 $1$ 的二进制位中，任意 $k$ 个二进制位的乘积之和。

于是不管三七二十一先枚举这些二进制位，考虑它们同时出现的概率有多大。我们抛开其他的所有二进制位，将原本 $\log V$ 个数字塞进这个只有 $k$ 位的线性基。如果这个线性基能够凑出所有位同时出现，那么贡献就是它们的积除以这个线性基能表示出来的所有可能的个数（假设 $l$ 为这个小线性基中保留下来的数的个数，那么除以的这个数就是 $2^l$），否则贡献为 $0$。

如何输出贡献？考虑到我们所除的每个数都是 $2^l$ 且 $l\leq k$，因此干脆维护答案的 $2^k$ 倍。最后除掉即可。

时间复杂度？应该是 $O(klog^{k+1} V)$。考虑到 $k$ 足够大的时候会导致系数相当大，也就是答案会足够大，但是答案不超过 $2^{63}$，所以此时 $V$ 足够小。这样并不会超时。

代码太难看了，只放核心部分。[提交记录。](https://www.luogu.com.cn/record/221247266)

```cpp
#define int unsigned long long
int n,k,a[1000050],len,R[100][100],num[10];
struct XorBase{
	int a[100],len;
	void init(int l){len=l;for(int i=0;i<=len;i++)a[i]=0;}
	void insert(int x){
		for(signed i=len-1;i>=0;i--)
			if((x>>i)&1ll){if(a[i]==0){a[i]=x;return;}else x^=a[i];}
	}
	int check(){
		int x=0;
		for(signed i=len-1;i>=0;i--)
			if(!((x>>i)&1ll)){if(a[i])x^=a[i];else return 0;}
		return 1;
	}
	int length(){
		int cnt=0;
		for(int i=0;i<len;i++)cnt+=(a[i]!=0);
		return cnt;
	}
}A,B;
int tmp[N];
__int128 ans;
void subsolve(){
	B.init(k);
	int sum=0;
	for(int i=0;i<len;i++){
		tmp[i]=0;
		for(int j=0;j<k;j++){
			if(i==0)sum+=num[j+1];
			tmp[i]+=R[i][num[j+1]]<<j;
		}
		B.insert(tmp[i]);
	} 
	if(B.check())ans+=(__int128(1)<<(k-B.length()+sum));
}
void dfs(int x){
	if(x==k+1){
		subsolve();
		return;
	}
	for(int i=0;i<len;i++){
		num[x]=i;
		dfs(x+1);
	}
}
void solve(){//主函数被我删了，调用它吧
	cin>>n>>k;
  //k=1的时候不知道为啥WA了。我单独写了处理。处理方案就是将所有输入按位或并除以2。
	for(int i=1;i<=n;i++){
		cin>>a[i];
		for(int j=0;j<=63;j++)
			if((a[i]>>j)==0){len=max(len,j);break;}
	}
	A.len=len;
	for(int i=1;i<=n;i++)A.insert(a[i]);
	for(signed i=0;i<len;i++){
		for(signed j=0;j<len;j++){
			if((A.a[i]>>j)&1ll)R[i][j]=1;
		}
	}
	dfs(1);
	cout<<(int)(ans/(1<<k));
	int last=ans%(1<<k);
	if(last==0)return;
	cout<<".";
  //不会处理啊，我是手算的，别忘了输出last/(1<<k);
}
```
