无需其它数据结构的辅助，对 Manacher 算法进行朴素地收缩的复杂度即为正确的。
****
对于本题很容易想到直接使用 Manacher 算法，维护当前回文半径内的问号数量，并在拓展时动态维护所有合法串的问号数量和。

令 $l_i$ 为以 $i$ 为回文中心的最长回文半径。主要问题为，Manacher 算法的流程需要把 $l_i$ 初始化为 $\min(l_{2mid-i},r-i)$，其中 $r,mid$ 分别为目前回文串右端点的最大值与对应的回文中心，**如果有多个回文中心取到同样的右端点，$mid$ 取其中最大的**。此时如果 $l_{2mid-i}>r-i$，我们无法直接得到收缩至 $r-i$ 的信息。

考虑直接暴力收缩，事实上这样的复杂度是正确的。考虑如果 $l_{2mid-i}>r-i$，那么 $(i,i+l_i)$ 必定会更新 $(mid,r)$，每次收缩都会带来 $2(r-mid)$ 至少减 $1$，同时每次扩张都最多让 $2(r-mid)$ 增加 $2$。由于 Manacher 算法流程最多扩张 $O(n)$ 次，故收缩次数也同样为 $O(n)$ 的。

时间复杂度 $O(n)$。

参考代码：

```cpp
const int N=1e7+10;
int n,m,rp[N],cur[N];
ll sum[N];
lll ans;
char s[N];
inline int len(int l,int r){ return (r+1>>1)-(l>>1); }
int main(){
	n=read();
	s[0]='~';
	for(int i=1;i<=n;i++)
		s[i*2-1]=getc(),s[i*2]='|';
	n*=2;
	for(int i=1,r=0,mid;i<=n;i++){
		if(r>=i){
			int p=mid*2-i;
			rp[i]=rp[p],cur[i]=cur[p],sum[i]=sum[p];
			while(rp[i]>r-i){
				if(cur[i]*2>=len(p-rp[i],p+rp[i])&&s[p+rp[i]]!='|') sum[i]-=cur[i];
				cur[i]-=(s[p+rp[i]]=='?')*2,rp[i]--;
			}
		}else{
			if(s[i]=='?') cur[i]=sum[i]=1;
		}
		while(s[i-rp[i]-1]==s[i+rp[i]+1]){
			rp[i]++,cur[i]+=(s[i+rp[i]]=='?')*2;
			if(cur[i]*2>=len(i-rp[i],i+rp[i])&&s[i+rp[i]]!='|') sum[i]+=cur[i];
		}
		ans+=(lll)sum[i]*(i+1)/2;
		if(i+rp[i]>=r) r=i+rp[i],mid=i;
	}
	write(ans);
	flush();
}
```
