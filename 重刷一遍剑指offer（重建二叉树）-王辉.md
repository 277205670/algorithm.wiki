### 重建二叉树 
    输入某二叉树的前序遍历和中序遍历的结果，请重建出该二叉树。假设输入的前序遍历和中序遍历的结果中都不含重复的数字。例如输入前序遍历序列{1,2,4,7,3,5,6,8}和中__序遍历序列{4,7,2,1,5,3,8,6}，则重建二叉树并返回。
**开始的做法（思考错误，没有先判断出in数组中与pre[spre]相等的那个数据）**
   sin        ein
in [      spre    ]
       pre[     sin     ]
          spre       epre
in数组从spre位置被分开
public class Solution {
    public TreeNode reConstructBinaryTree(int [] pre,int [] in) {
        if (pre==null || pre.length==0 || in==null || in.length==0) {
            return null;
        }
        return process(pre, 0, pre.length-1, in, 0, in.length-1);
    }
    
    public TreeNode process (int[] pre, int spre, int epre, int[] in, int sin, int ein) {
        if(spre>epre || sin>ein) {
            return null;
        }
        TreeNode head = new TreeNode(pre[spre]);
        head.left = process(pre ,spre+1,sin, in, sin, spre-1);
        head.right = process(pre ,sin ,sin+(epre-sin) , in, spre+1, ein);
        return head;
        
    }
}

正确答案
   sin        ein
in [      i    ]
pre       [     (spre+(i-sin))   ]
          spre                  epre
in数组中，由i位置分开两部分，每一部分与pre数组中分成的两部分长度应该一样，in数组中左边位置长为（i-sin），因此pre数组中，切分的位置应该为（spre+（i-sin））。
public class Solution {
    public TreeNode reConstructBinaryTree(int [] pre,int [] in) {
        if(pre==null || pre.length==0 || in==null || in.length==0) return null;
        return process(pre, 0, pre.length-1, in, 0, in.length-1);
    }
    
    public TreeNode process(int[] pre, int spre, int epre, int[] in, int sin, int ein) {
        if(spre>epre || sin>ein) {
            return null;
        }
        TreeNode node = new TreeNode(pre[spre]);
        for (int i=0; i<in.length; ++i) {
            if(in[i]==pre[spre]) {
                node.left = process(pre, spre+1, (spre+i-sin), in, sin, i);
                node.right = process(pre, (spre+i-sin+1), epre, in, i+1, ein);
                break;
            }
        }
        return node;
    }
}