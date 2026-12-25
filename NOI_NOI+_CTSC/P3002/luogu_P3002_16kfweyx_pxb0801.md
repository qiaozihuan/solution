### 优秀的 SA 预处理+线段树优化 dp

## 1.分析：

**为了简化表达，我们规定输入的第一个字符串为原串，第二个字符串为匹配串。**


首先这个读入真的太鸡肋了，给一下我的处理方法，就是类似于快读，一个一个字符读入。

```cpp
void read(char &c){
	c=getchar();
	while(!(c>='A'&&c<='Z')) c=getchar();
}
......
for(int i=1;i<=n;i++) read(s[i]);
```

我们容易设计出一个 dp，$f_i$ 表示拼到第 $i$ 个位置所需的最少子串。设在位置 $i$ 往前最多可以一次拼 $a_i$ 的长度，即 $s_{i-a_i+1}\sim s_i$ 为 $i$ 结尾，原串的最长子串。转移方程为：$f_i \gets \min_{j=i-a[i]}^{i-1} f_j+1$。

显然，这是可以用线段树维护区间最小值轻松解决的。问题的重点便为求 $a$ 数组。

看到子串、最长公共子串，我们容易想到后缀数组。将两字符串拼在一起，中间分隔开。对于每个起始位置在匹配串的后缀，它与原串的最长公共子串就是后缀排好序后距离它最近的两个起始位置在原串中的点（一前一后）与它的最长公共子串。用 ST 表维护 $height$ 数组区间最小值即可。

但是我们发现，我们得到了每个位置开始向后的最长能匹配的长度，这与刚刚的 dp 是反的。没有关系，倒着 dp 就可以了。转移就是：$f_i \gets \min_{j=i+a[i]}^{i-1} f_j+1$。

## 2.代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=100005;
int ln,lm,n,nw,t[N],sa[N],rk[N],tmp[N],h[N],a[N],ST[N][20],f[N];
char s[N];
void read(char &c){
	c=getchar();
	while(!(c>='A'&&c<='Z')) c=getchar();
}
void get_SA(){
	nw='z';
	memset(t,0,sizeof(t));
	for(int i=1;i<=n;i++){
		t[rk[i]=s[i]]++;
	}
	for(int i=1;i<=nw;i++){
		t[i]+=t[i-1];
	}
	for(int i=n;i>=1;i--){
		sa[t[rk[i]]--]=i;
	}
	for(int k=1;k<=n;k<<=1){
		memset(t,0,sizeof(t));
		int cnt=0;
		for(int i=n-k+1;i<=n;i++){
			tmp[++cnt]=i;
		}
		for(int i=1;i<=n;i++){
			if(sa[i]>k){
				tmp[++cnt]=sa[i]-k;
			}
		}
		for(int i=1;i<=n;i++){
			t[rk[i]]++;
		}
		for(int i=1;i<=nw;i++){
			t[i]+=t[i-1];
		}
		for(int i=n;i>=1;i--){
			sa[t[rk[tmp[i]]]--]=tmp[i];
		}
		swap(tmp,rk);
		rk[sa[1]]=1,cnt=1;
		for(int i=2;i<=n;i++){
			if(tmp[sa[i]]==tmp[sa[i-1]]&&tmp[sa[i]+k]==tmp[sa[i-1]+k]){
				rk[sa[i]]=cnt;
			}
			else{
				rk[sa[i]]=++cnt;
			}
		}
		if(cnt==n) break;
		nw=cnt;
	}
}
void get_Height(){
	int k=0;
	for(int i=1;i<=n;i++){
		if(rk[i]==1) continue;
		if(k) k--;
		for(int j=sa[rk[i]-1];j+k<=n&&i+k<=n&&s[i+k]==s[j+k];) k++;
		h[rk[i]]=k;
	}
}
int query(int l,int r){
	int lg2=__lg(r-l+1);
	return min(ST[l][lg2],ST[r-(1<<lg2)+1][lg2]);
}
void init(){
	for(int i=1;i<=n;i++){
		ST[i][0]=h[i];
	}
	for(int j=1;j<=17;j++){
		for(int i=1;i<=n;i++){
			if(i+(1<<j-1)>n) ST[i][j]=ST[i][j-1];
			else ST[i][j]=min(ST[i][j-1],ST[i+(1<<j-1)][j-1]);
		}
	}
}
struct segtree{
	int tr[N<<2];
	void push_up(int x){
		tr[x]=min(tr[x<<1],tr[x<<1|1]);
	}
	void update(int x,int l,int r,int w,int k){
		if(l==r){
			tr[x]=k;
			return;
		}
		int mid=l+r>>1;
		if(mid>=w) update(x<<1,l,mid,w,k);
		else update(x<<1|1,mid+1,r,w,k);
		push_up(x);
	}
	int query(int x,int l,int r,int L,int R){
		if(l>=L&&r<=R) return tr[x];
		int mid=l+r>>1,ans=1e9;
		if(mid>=L) ans=min(ans,query(x<<1,l,mid,L,R));
		if(mid<R) ans=min(ans,query(x<<1|1,mid+1,r,L,R));
		return ans;
	}
}seg;
int main(){
	cin>>ln>>lm;
	for(int i=1;i<=ln;i++){
		read(s[i]);
	}
	s[ln+1]='$';
	for(int i=ln+2;i<=ln+lm+1;i++){
		read(s[i]);
	}
	n=ln+lm+1;//n是总长度，ln是原串长，lm是匹配串长
	get_SA();
	get_Height();
	init();
	int lst=1;
	for(int i=2;i<=n;i++){
		if(sa[i]<=ln){
			for(int j=lst+1;j<i;j++){
				a[sa[j]-ln-1]=max(query(lst+1,j),query(j+1,i));//对两个连续的起始位置在原串中的点之间的点求a数组值
			}
			lst=i;
		}
	}
	memset(seg.tr,0x3f,sizeof(seg.tr));
	f[lm+1]=0;
	seg.update(1,1,lm+1,lm+1,0);//注意预处理
	for(int i=lm;i>=1;i--){
		f[i]=seg.query(1,1,lm+1,i+1,i+a[i])+1;
		seg.update(1,1,lm+1,i,f[i]);
	}
	cout<<f[1];
	return 0;
}
```
