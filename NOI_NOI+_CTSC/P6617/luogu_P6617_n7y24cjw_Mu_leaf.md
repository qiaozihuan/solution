## [思路]

先考虑如果没有修改操作，那么直接记录当前这个数的前驱即可。

- 前驱的定义：在这个数前面第一个且和为 $w$ 的数的位置。

那加上修改操作呢？

显然我们如果继续使用刚才对前驱的定义一次修改的可能会影响 $O(n)$ 级别的数。很巧的转换：如果第 $x$ 个数的前驱位置在前一个与 $x$ 相同的数前面，则该前驱为 $0$。显然是对的。

那么我们修改一次的操作只会影响 $5$ 个位置的数：

在这令 $x$ 为当前位置改之前的数，$y$ 为改之后的数。

- 当前位置。
- 后面第一个与 $x$ 相同的数。
- 后面第一个与 $x$ 相加和为 $w$ 的数。
- 后面第一个与 $y$ 相同的数。
- 后面第一个与 $y$ 相加和为 $w$ 的数。

考虑的每个数的前驱可以 $O(\log n)$ 算出来，于是可以要查询某个数的前驱时再找到这个数的前驱，虽然常数大，但会好写很多。

# Code:
--
```cpp
#include <bits/stdc++.h>
// #define int long long
#define ls (x<<1)
#define rs (x<<1|1)
#define mid ((l+r)>>1)
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>
	void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T,typename ...Args>
	void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>
	void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>
	void write(T x,Args ...args) {write(x);write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);putch('\n');}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
const int N=5e5+5;
int n,m,w;
int a[N],vis[N],cnt,pre[N],op[N];
set<int> s[N];
struct SGT{
	int tr[N<<2];
	
	void pushup(int x){tr[x]=max(tr[ls],tr[rs]);}
	void build(int x,int l,int r){
		if(l==r){
			tr[x]=pre[l];
			return;
		}
		build(ls,l,mid);build(rs,mid+1,r);
		pushup(x);
	}
	void change(int x,int l,int r,int k,int v){
		if(l==r){
			tr[x]=v;
			return;
		}
		if(k<=mid) change(ls,l,mid,k,v);
		else change(rs,mid+1,r,k,v);
		pushup(x);
	}
	int query(int x,int l,int r,int lt,int rt){
		if(l>=lt && r<=rt){
			return tr[x];
		}
		int ans=0;
		if(lt<=mid) ans=max(ans,query(ls,l,mid,lt,rt));
		if(rt >mid) ans=max(ans,query(rs,mid+1,r,lt,rt));
		return ans;
	}
}t;
int fpre(int x){
    auto it1=s[a[x]].lower_bound(x),it2=s[w-a[x]].lower_bound(x);
    if(it2==s[w-a[x]].begin()) return 0;
    if(it1==s[a[x]].begin()) return *(--it2);
	--it1,--it2;
    if(*it1>*it2) return 0;
    return *it2;    
}
signed main(){
	read(n,m,w);
	for(int i=1;i<=n;i++){
		read(a[i]),t.change(1,1,n,i,fpre(i)),s[a[i]].insert(i);
	}
	// for(int i=1;i<=n;i++) cout << fpre(i) << "\n";
	for(int i=1,opt,x,y;i<=m;i++){
		read(opt,x,y);
		if(opt==1){
			// if(a[x]==y) continue;
			vector<int> upd;
            
            //nxtx 后面第一个与它原本相同的数
            auto it=s[a[x]].upper_bound(x);
            if(it!=s[a[x]].end()){
                upd.push_back(*it);
            }  
            //nxtx
            //nxtw-x 后面第一个和它原本相加为w的数
            it=s[w-a[x]].upper_bound(x);
            if(it!=s[w-a[x]].end()){
                upd.push_back(*it);
            }
            //nxtw-x
            //x 本身
            s[a[x]].erase(x);
            s[a[x]=y].insert(x);
            upd.push_back(x);
            //x
            //nxtx 后面第一个与它改后相等的数
            it=s[a[x]].upper_bound(x);
            if(it!=s[a[x]].end()){
                upd.push_back(*it);
            }
            //nxtx
            //nxtw-x 后面第一个与它改后相加为w的数
            it=s[w-a[x]].upper_bound(x);
            if(it!=s[w-a[x]].end()) upd.push_back(*it);
            //nxtw-x
            for(auto p:upd){
                t.change(1,1,n,p,fpre(p));
            }
		}else{  
 			x^=cnt,y^=cnt;
			if(t.query(1,1,n,x,y)>=x) cnt++,put("Yes");
			else put("No");
		}
	}
	flush();
	return 0  ;
}
/*
10 14 10
1 2 3 4 5 6 7 8 9 0
1 6 2
1 4 8
1 5 2
1 5 8
2 4 5
1 4 2
1 3 8
1 7 2
1 6 8
1 5 5
1 5 2
1 5 8
1 4 5
2 4 6
*/
```
