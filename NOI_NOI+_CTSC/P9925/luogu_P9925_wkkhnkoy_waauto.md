一个非常典的贪心。

首先先考虑那个非常经典的原问题。

你按照 $r$ 排个序，每次优先取 $r$ 比较小的线段即可。

这样显然是最优的，归纳法可以证明。

由于 $v$ 可以重复，那么此时你有一个操作就是给目前的答案 $-1$，然后输出的时候每一个都指向最后一个线段。

这样你就有了高贵的 $15$ 分。

那么本题最麻烦的部分其实就是如何构造一个方案，满足题意得情况下答案不需要 $-1$。

我们还是考虑原来那个经典的选线段问题。

我们先记录出来要跑出来的答案，我们发现，第一组的线段 $r$ 端点靠左会比较优。

我们同样使用数学归纳法，当确定了前一组的答案，那么后一组显然 $r$ 分别较小会更优一些。

这样我们就得到了一个和第一种问题一样的贪心方式。

那么我们就可以考虑一个类似于双序列扩展那题的做法。

首先把整个序列排个序，跑出第一个答案。

我们维护双指针表示考虑到了多少个线段，我们选了多少线段。

维护两个数组表示你目前选择的答案，每次的时候把 $u$ 丢进第一个数组， $v$ 丢进第二个数组，然后两个数组是一个**相互管辖**的关系，每次贪心的向前跳答案，最后如果第二个数组没装满再把指针减小一个单位。

那么这道题就做完了。

一下是一个参考的代码。

```cpp
#include <bits/stdc++.h>
#define S cerr << "SYT AK IOI" <<endl;
#define M cerr << "MKF AK IOI" <<endl;
#define CONNECT_BASE(x,y) x##y
#define CONNECT(x,y) CONNECT_BASE(x,y)
#define DEBUG_BASE(x) cerr<<#x<<'='<<x<<' '
#define DEB_1(x) DEBUG_BASE(x)
#define DEB_2(x,y) DEB_1(x),DEB_1(y)
#define DEB_3(x,y,z) DEB_1(x),DEB_2(y,z)
#define DEB_4(x,y,z,w) DEB_1(x),DEB_3(y,z,w)
#define DEB_5(a,b,c,d,e) DEB_1(a),DEB_4(b,c,d,e)
#define DEB_6(a,b,c,d,e,f) DEB_1(a),DEB_5(b,c,d,e,f)
#define COUNT_BASE(_1,_2,_3,_4,_5,_6,x,...) x
#define COUNT(...) COUNT_BASE(__VA_ARGS__,6,5,4,3,2,1,0)
#define D(...) std::cerr << "[In Line " << __LINE__ << "]: ",CONNECT(DEB_,COUNT(__VA_ARGS__))(__VA_ARGS__) , cerr << '\n'

using namespace std;
const int N=5e5+5;
struct node{
	int l,r,id;
	bool operator <(const node &x)const{
		if(r==x.r)return l>x.l;
		return r<x.r;
	}
}a[N],c[N];
int b[N<<1];
vector<int>ans;	int n;
vector<node>s;
bool vis[N];
int ao[N];
struct un{
	int l,r,id;
	bool operator <(const un &x)const{
		return l<x.l;
	}
};
int anss[N],nxt[N],r[N],r2[N];
inline bool ck(){
	int l=0;
	r[0]=-1;
	anss[0]=nxt[0]=-1;
	for(int i=1;i<=n;i++){
		if(a[i].l>=r2[l] and anss[l] and nxt[l]){
			l++;
			anss[l]=a[i].id;
			r[l]=a[i].r;
		}
		else if(!nxt[l] and a[i].l>=r[l-1]){
			nxt[l]=a[i].id;
			r2[l]=a[i].r;
		}
	}
	if(!nxt[l])l--;
	if(l!=(int)ans.size())return 0;
	cout<<l<<endl;
	for(int i=1;i<=l;i++)cout<<anss[i]<<" "<<nxt[i]<<endl;
	return 1;
}
int main(){
	cin.tie(nullptr)->sync_with_stdio(false);

	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i].l>>a[i].r,a[i].id=i;
	sort(a+1,a+1+n);
	int pre=-1,d=0;
	for(int i=1;i<=n;i++){
		if(a[i].l>=pre)pre=a[i].r,d++,ans.push_back(a[i].id),vis[a[i].id]=1,s.push_back(a[i]);
	}
	if(ck()){
//		cout<<ans.size()<<endl;
//		for(int i=0;i<(int)ans.size();i++)cout<<ans[i]<<" "<<ao[i]<<endl;
		return 0;
	}
	cout<<ans.size()-1<<endl;
	for(int i=0;i+1<(int)ans.size();i++){
		cout<<ans[i]<<" "<<ans[ans.size()-1]<<endl;
	}
	return 0;
}
```
