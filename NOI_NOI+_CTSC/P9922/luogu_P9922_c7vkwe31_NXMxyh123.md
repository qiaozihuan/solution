我们记紧接着一个串出现次数最多得字符为 $mx$。
若当前字符串长度为 $k$ 的后缀为 $s$，则在字符串后加入 $mx_s$ 后，紧接着 $s$ 出现次数最多的字符一定仍然是 $mx_s$，那么当字符串的后缀再次变为 $s$ 时，加入的字符一定还是 $mx_s$，由此可知答案为若干长度不超过 $n$ 的循环构成。题目要求我们输出字符串下标为 $a$ 到 $b$ 的内容，我们可以用后缀自动机储存和更新每个长度为 $k$ 的字串的 $mx$，当 $a$ 较大时直接将其对循环长度取模即可。若初始时字符串长度为 $k$ 的后缀仅出现一次，则不断在字符串末尾加入 ```a```，显然最多加 $n$ 次就会让长度为 $k$ 的后缀不止出现一次（最坏情况是加入 $n$ 个 ```a```，此时后缀全为 ```a```），此时字符串在之后的更新过程中一定不会出现长度为 $k$ 的后缀仅出现一次的情况（相当于有个指针在非末尾处移动）。

code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000005;
#define ll long long
char s[N<<1],ans[N];
struct state{
	int nxt[26],fa,len,sum[26],mx,mxi;
	void ins(int x){
		++sum[x];
		if(sum[x]>mx)mx=sum[x],mxi=x;
		else if(sum[x]==mx)mxi=min(mxi,x);
	}
	int nx(){
		return nxt[mxi];
	}
}st[N<<2];
int n,k,tot,last,LEN,v[N<<2],cnt,TT;
ll a,b;
void insert(int x,int le){
	int p1=++tot,p2=last;
	st[p1].len=le;
	while(p2!=-1&&!st[p2].nxt[x]){
		st[p2].nxt[x]=p1,p2=st[p2].fa;
	}
	if(p2==-1){
		st[p1].fa=0;
	}
	else{
		int p3=st[p2].nxt[x];
		if(st[p2].len+1==st[p3].len){
			st[p1].fa=p3;
		}
		else{
			int p4=++tot;
			st[p4]=st[p3],st[p4].len=st[p2].len+1;
			while(p2!=-1&&st[p2].nxt[x]==p3){
				st[p2].nxt[x]=p4,p2=st[p2].fa;
			}
			st[p1].fa=st[p3].fa=p4;
		}
	}
	last=p1;
}
int main(){
	scanf("%d%d%lld%lld",&n,&k,&a,&b),LEN=b-a+1;
	scanf(" %s",s+1),st[0].len=0,st[0].fa=-1;
	for(int i=1;i<=n;++i)insert(s[i]-'a',i);
	int nw=0;
	for(int i=1;i<=k;++i)nw=st[nw].nxt[s[i]-'a'];
	for(int i=k+1;i<=n;++i){
		st[nw].ins(s[i]-'a'),nw=st[nw].nxt[s[i]-'a'];
		while(st[st[nw].fa].len>=k)nw=st[nw].fa;
	}
	while(!st[nw].mx){
		s[++n]='a',insert(0,n),st[nw].ins(0),nw=st[nw].nxt[0];
		while(st[st[nw].fa].len>=k)nw=st[nw].fa;
	}
	int _nw=nw,pr,sum1=0,sum2=0;
	while(1){
		pr=nw,nw=st[nw].nx();
		while(st[st[nw].fa].len>=k)nw=st[nw].fa;
		if(v[nw]==2)break;
		if(v[nw]==1&&!TT)TT=pr;
		++v[nw];
	}
	for(int i=1;i<=tot;++i)sum1+=(v[i]==1),sum2+=(v[i]==2);
	if(n+sum1>=a){
		if(n>=a){
			for(int i=a;i<=n;++i)ans[++cnt]=s[i];
			LEN-=(n-a+1),a=n+1;
		}
		int nw=_nw;
		for(int i=n+1;i<a;++i){
			nw=st[nw].nx();
			while(st[st[nw].fa].len>=k)nw=st[nw].fa;
		}
		for(int i=a;i<=a+LEN-1;++i){
			ans[++cnt]=st[nw].mxi+'a';
			nw=st[nw].nx();
			while(st[st[nw].fa].len>=k)nw=st[nw].fa;
		}
	}
	else{
		a-=(n+sum1);
		a=(a-1)%sum2+1,nw=TT;
		for(int i=1;i<a;++i){
			nw=st[nw].nx();
			while(st[st[nw].fa].len>=k)nw=st[nw].fa;
		}
		for(int i=1;i<=LEN;++i){
			ans[++cnt]=st[nw].mxi+'a';
			nw=st[nw].nx();
			while(st[st[nw].fa].len>=k)nw=st[nw].fa;
		}
	}
	printf("%s\n",ans+1);
	return 0;
}
```
