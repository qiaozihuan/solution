noip 模拟 T3，感觉没有紫
## 题意
给你 $n$ 个电台，对于任意两个开启的电台互相影响，当且仅当这两个电台的编号不互质，初始每个电台均关闭，给定 $q$ 此操作，S 操作将编号为 $x$ 的电台转换状态，开变关，关变开，C 操作让你输出 $l$ 到 $r$ 的电台是否有影响。
## 思路
首先可以发现，对于 $a,b$ 不互质，当且仅当 $a$ 与 $b$ 有至少一个共同质因子，所以我们可以开很多个 set 记录，第 $i$ 个 set 记录有哪些数有质因子 $p_i$，$p_i$ 表示第 $i$ 大的质数。

可以发现对于一个区间 $[l,r]$，我们只要找到一个开启的电台 $i(l\le i\le r)$，和一个开起的电台电台 $j(j<i)$，$i$ 与 $j$ 互质，且 $l \le j$，那么这个区间就会有电台互相影响，显然我们可以对于每个 $x(1\le x \le n)$，记录编号比他小且与他相互影响，同时编号最大的电台 $a_x$，我们在查询区间时就找当前区间 $[l,r]$ 最大的 $a_i(l\le i \le r)$，判断这个值是否大于 $l$ 就好了，这个区间最大值显然可以用线段树维护。

那怎么找 $a_x(1\le x \le n)$ 呢？ 结合之前的 set，可以想到，将 $x$ 插入 set 后，他的前一个元素就是编号比 $x$ 小且与 $x$ 的公因子有 $p_i$，同时编号最大的那个，所以我们只要找 $x$ 的每个质因子对应的 set 的 $x$ 的前一个元素的最大值就是 $a_x$，自然就好用线段树处理了。

不过为了跟方便使用线段树，我们可以将一个数的质因子拆出来，对应一段区间，记录一下左右端点，这样就跟方便了。

代到题当中，C 操作很类似于链表，插入就将 $a$ 变为前一个，后一个的 $a$ 变为当前值，并加入他需要进的 set，删除就将后一个的 $a$ 变为前一个，并将他的 $a$ 变为 $0$，这就相当于关掉了，同时在他进的 set 里用迭代器删除他。
## code
```c++
#include<bits/stdc++.h>
bool Memory_start;
void debug();
using namespace std;
inline int read(){
    char c=getchar();
    int ret=0,f=1;
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        ret=(ret<<3)+(ret<<1)+c-'0';
        c=getchar();
    }return ret*f;
}
inline void write(int x,int op=0){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10,0);
    putchar((char)(x%10+'0'));
    if(op){
        if(op>0)puts("");
        if(op<0)putchar(' ');
        if(op==0)puts("114514");
    }
}
int n,q;
int sum;//总区间长度
int pcnt;//质数技术
bitset<1000001>f;//在筛素数与体面的改变状态中使用，为省空间开bitset
char cnt[1000001];//质因子个数，为省空间开char
int v[1000001][10];//数组vi表示i的所有质因子
int tr[10000001];
int st[1000001],ed[1000001];//左右端点
set<int>s[79000];
inline void update(int id,int l,int r,int x,int v){
	if(l==r){
		tr[id]=v;
		return ;
	}int mid=l+r>>1;
	if(x<=mid)update(id<<1,l,mid,x,v);
	else update(id<<1|1,mid+1,r,x,v);
	tr[id]=max(tr[id<<1],tr[id<<1|1]);
}
inline int find(int id,int l,int r,int s,int t){
	if(s<=l&&r<=t)return tr[id];
	int mid=l+r>>1,ret=0;
	if(s<=mid)ret=max(ret,find(id<<1,l,mid,s,t));
	if(mid<t)ret=max(ret,find(id<<1|1,mid+1,r,s,t));
	return ret;
} 
signed main(){
	ios::sync_with_stdio(0);
    n=read(),q=read();
    for(int i=2;i<=n;i++){
        if(!f[i]){
			v[i][cnt[i]++]=++pcnt;
	        for(int j=i<<1;j<=n;j+=i){
	        	f[j]=1;//打标记
	            v[j][cnt[j]++]=pcnt; //加入质因子
	        }
		}
    }sum=2;
    st[1]=ed[1]=1;//1也配有区间的好吗？
	for(int i=1;i<=n;i++){
		st[i]=sum,ed[i]=sum+cnt[i]-1;//记录区间左右端点
		sum+=cnt[i];//将这个区间长度并到总区间长度去
	}
    f=0;
    set<int>::iterator tmp,it,temp;//也是为省空间（？
    for(int i=1;i<=q;++i){
        char op=getchar();
        while(op!='S'&&op!='C') op=getchar();//优化
        if(op=='S'){
        	int t,x=read();
        	if(f[x]){//删除
				for(int j=st[x];j<=ed[x];++j){
					t=v[x][j-st[x]];
					if(s[t].size()==1){
						s[t].clear();
						continue;
					}
					tmp=s[t].lower_bound(j);
					it=s[t].end(); --it;
					bool ff=false;
					if(tmp==s[t].begin()){
						ff=true;
						++tmp;
						update(1,1,sum,(*tmp),0);
					}
					else if(tmp!=it){
						ff=true;
						++tmp;
						temp=tmp;
						--temp,--temp;
						update(1,1,sum,(*tmp),(*temp));
					}
					if(ff)--tmp;
					s[t].erase(j);
	        		update(1,1,sum,j,0);
				} 
			}else{//插入
				for(int j=st[x];j<=ed[x];++j){
					t=v[x][j-st[x]];
					if(s[t].size()==0){
						s[t].insert(j);
						continue;
					}
					tmp=s[t].lower_bound(j);
					if(tmp!=s[t].end()){
						update(1,1,sum,(*tmp),j);
					}
					temp=tmp;
					if(temp!=s[t].begin()){
						--temp;
						update(1,1,sum,j,(*temp));
					}
					s[t].insert(j);
				}
			}
            //插入与删除的操作类似于链表
			f[x]=(f[x]?0:1);//改变状态
		}
        else{
            int l=read(),r=read();
            int t=find(1,1,sum,st[l],ed[r]);//区间最大值
            if(t>=st[l])printf("yes\n");//输出总会吧。。。
            else printf("no\n");
        }
    }
    return 0;
}//~*完结撒花*~
bool Memory_end;
void debug(){
	cerr<<"Time: "<<clock()<<" ms\n";
	cerr<<fixed<<setprecision(6)<<"Memory: "<<abs(&Memory_start-&Memory_end)/1024.0/1024.0<<" MB";
}
```
