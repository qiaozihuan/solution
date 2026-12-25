对 [Usada_Pekora 大神的题解](https://www.luogu.com.cn/article/3lnz5h8n) 做一些更多的解释。

能想出这个解法的也是神仙了，先膜拜一下。

二分和预处理部分不做赘述。

考虑先取小的尝试加。

一个增加量 $_\Delta x=a_{i}-b_{i}$（当且仅当 $b_{i}\le a_{i}$）何时会对当前的最大后缀和产生变化？

我们记录当前的最大后缀为和 $g$。

容易发现这些累加都只会发生在当前累加的最大后缀和 $g+_\Delta x>0$ 时，也就是对于这些 $g+_\Delta x<0$ 时的东西，我们把它累加上，不会对当前的 $g$ 在转移时造成任何影响（$g$ 需要与 $0$ 取 $\max$）。

这个不是充分条件，而是必要条件，考虑以当前数字结尾的一段最大后缀，当前数 $c_{i}<0$，而它之前的一段存在 $>0$ 的部分，不能对于其他的数也这么做。

这个时候不能盲目地把 $g$ 贪心掉。

再维护一个贪心的后缀和 $h$，处理那些增量是否合法：具体就是把 $h=\max(h+a_{i},0)$，（注意这里是 $0$，意味着 $h$ 并非一定是包含当前 $c_{i}$ 的后缀和）其中我们尝试检查那些对后缀和 $>0$ 部分有影响的数是否合法。

对于当前的所有数来说：

首先我们注意到那些 $g$ 加上后仍然为 $0$ 的数对于后缀和必定没有影响，它们不应当加到 $h$ 上（也就是与 $0$ 取 $\max$ 的过程中被赋值为 $0$ 了）。

其他的数都一定会对 $h$ 产生影响。

所以当 $h$ 超过限制 $lim$ 的时候，我们贪心地，选择最大的那些 $_\Delta x$ 使它不合法。

最后的判断只要保证剩下的未分配的 $k$ 都有位置接就好，实际上这里的 $g$ 一定都是合法的。

更多细节见注释。

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
template<typename T>
void in(T &n){
	n=0;char c=getchar();bool flag=0;
	for(;c<'0'||c>'9';c=getchar()) if (c=='-') flag=1;
	for(;c>='0'&&c<='9';c=getchar()) (n*=10)+=(c^48);
	if (flag) n=-n;
}
int wlsk[45];int wltp;
template<typename T>
void out(T n,char c=0){
	if (n==0){putchar('0');if (c)putchar(c);return ;}
	if (n<0) putchar('-'),n=-n;
	while(n) wlsk[++wltp]=(n%10),n/=10;
	while(wltp) putchar(wlsk[wltp--]^48);
	if (c) putchar(c);
}
const int N=2e5+5;
typedef long long ll1;
const ll1 inf=1e9+7;
int n,K;
ll1 a[N],b[N];
bool chose[N];
bool C[N];
bool FLAG=0;
void init(){
	in(n),in(K);
	for(int i=1;i<=n;i++)in(a[i]);
	for(int i=1;i<=n;i++)in(b[i]);
	int ca=0;
	for(int i=1;i<=n;i++){
		if(a[i]<=b[i])ca++,chose[i]=0;
		else chose[i]=1;
	}
	//我们假设要选的都是A。 
	if(ca>K){
		FLAG=1;
		//A多了，这个时候转化一下，多选K个B 
		for(int i=1;i<=n;i++){
			swap(a[i],b[i]),chose[i]^=1;
		}
		K=n-K,ca=n-ca;
	}
	K-=ca;//还要选多少个更少的A 
	//让我们把选B的一部分转换成更多的A 
}
struct Node{
	int pos;
	ll1 mx;
	bool operator <(const Node&o)const{
		return mx!=o.mx?mx<o.mx:pos<o.pos;
	}
};
set<Node>S;
set<Node>::iterator iter;
Node tmp;
bool check(ll1 lim){
	int rest=K;
	ll1 g=0,h=0;
	S.clear();
	for(int i=1;i<=n;i++){
		C[i]=chose[i];
		if(!chose[i]){//A更小 
		    g+=a[i];
		}else{//这里当前选的是B，可替换为更大的A。
			g+=b[i],
			S.insert((Node){i,a[i]-b[i]});//等待替换，这里加的是差值
		}
		if(g>lim)return 0;
		//最小限制不满足
		//g本身就是累加形式，所以之前的g<=现在的g,可以直接判
		while(rest&&g<=0&&!S.empty()){
			iter=S.begin();
			if(g+iter->mx<=0){
				rest--;
				g+=iter->mx;
				C[iter->pos]^=1;
				S.erase(iter);
			}else{
				tmp=*iter;S.erase(iter);
				S.insert((Node){tmp.pos,tmp.mx+g});
				break;
			}
		}//注意：这一部分的任何操作不会实质性影响答案
		//因为保持了g<0再判
		g=max(0ll,g),h=max(0ll,h+a[i]);
		//h作为一直累加的，排除了g的贡献，实际上是不断地挑战极限
		//但是如果达到了限制则必然需要替换掉最大的数，
		//使得它加不上去。（不能全部满足，必然舍弃最劣的）
		//由于g已经帮h填平了，所以h只是用来判断哪些能要的
		//h保证了选定的数的累加合法性
		while(h>lim&&!S.empty()){
			iter=S.end();iter--;
			h-=iter->mx;S.erase(iter);
		}
	}
	while(rest&&!S.empty()){
		iter=S.begin();
		C[iter->pos]^=1;
		rest--;S.erase(iter);
	}
	return !rest;//用完了 
}
ll1 ans=-1;
void work(){
	ll1 l=0,r=1e15+6,md;
	while(l<=r){
		md=(l+r)>>1;
		if(check(md)){
			ans=md,r=md-1;
		}else l=md+1;
	}
	check(ans);
	printf("%lld\n",ans);
	for(int i=1;i<=n;i++)C[i]^=FLAG;
	for(int i=1;i<=n;i++){
		C[i]?printf("B"):printf("A");
	}
}
int main(){
	init();
	work();
	return 0;
}
```
