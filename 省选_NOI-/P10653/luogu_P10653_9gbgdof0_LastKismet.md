首先若 $t$ 分界位置不为 $s$ 子集必然不行。

你考虑按 $t$ 分界划分为若干子任务处理。问题转化为要将一个区间合并成一个颜色。注意判定过程中区间交界处的片段不可被操作否则会连接两个区间。

长度更大的可以合并长度更小的，则选非目标色进行操作不优，那么直接链表 $O(n)$ 模拟即可。

```cpp
const int N=1e6+5;

int n;
string s,t;

void INIT(){}
void MAIN(){
	read(s,t);
    n=s.size();s=' '+s,t=' '+t;
    if(s.size()!=t.size())return put("No");
    vec<int> vs;vs.pub(0);
    repl(i,1,n)if(s[i]!=s[i+1])vs.pub(i);vs.pub(n);
    int it=0;
    repl(i,1,n)if(t[i]!=t[i+1]){
        while(it<vs.size()&&vs[it]<i)++it;
        if(vs[it]!=i)return put("No");
    }
    sto int ne[N],la[N],ed[N];
    it=1;
    for(int l=1,r=1;l<=n;l=++r){
        while(r<n&&t[r+1]==t[r])++r;
        int fn=0;ne[0]=0;
        while(vs[it]<l)++it;
        for(;it<vs.size()&&vs[it]<=r;++it)if(s[vs[it]]==t[l]){int t=vs[it-1]+1;ne[la[t]=fn]=t,ed[t]=vs[it],ne[t]=0,fn=t;}
        if(!fn||l!=1&&ne[0]!=l||r!=n&&ed[fn]!=r)return put("No");
        for(int it=ne[0];it;it=ne[it]){
            while(1){
                bool pd=0;
                if(it!=l){
                    int jt=la[it];
                    if(!jt){
                        if(it-l<ed[it]-it+1)ne[la[l]=0]=l,ne[la[ne[it]]=l]=ne[it],ed[l]=ed[it],it=l,pd=1;
                    }else{
                        if(it-ed[jt]-1<ed[it]-it+1)ne[la[ne[it]]=jt]=ne[it],ed[jt]=ed[it],it=jt,pd=1;
                    }
                }
                if(ed[it]!=r){
                    int jt=ne[it];
                    if(!jt){
                        if(r-ed[it]<ed[it]-it+1)ed[it]=r,pd=1;
                    }else{
                        if(jt-ed[it]-1<ed[it]-it+1)ne[la[ne[jt]]=it]=ne[jt],ed[it]=ed[jt],pd=1;
                    }
                }
                if(!pd)break;
            }
        }
        if(ne[ne[0]]||ne[0]!=l||ed[ne[0]]!=r)return put("No");
    }put("Yes");
}
```
