Some of these may be easy to implement, I just haven't had a good example to base the implementation on & test against.

# Operands

* Groupshared memory
* Indexable temp registers

# Functions & Flow control instructions

* [OPCODE_INTERFACE_CALL](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447069(v=vs.85).aspx)
* [OPCODE_CALL](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446849(v=vs.85).aspx)
* [OPCODE_CALLC](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446847(v=vs.85).aspx)
* [OPCODE_RET](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447216(v=vs.85).aspx) (this assumes that we don't have a 'callstack' of function calls to return from, and ends the shader currently)

# Texture instructions

* [OPCODE_LOD](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447175(v=vs.85).aspx)
* [OPCODE_GATHER4](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447088(v=vs.85).aspx)
* [OPCODE_GATHER4_C](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447080(v=vs.85).aspx)
* [OPCODE_GATHER4_PO](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447084(v=vs.85).aspx)
* [OPCODE_GATHER4_PO_C](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447082(v=vs.85).aspx)
* [OPCODE_SAMPLE_POS](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447224(v=vs.85).aspx)
* [OPCODE_SAMPLE_INFO](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447223(v=vs.85).aspx)
* OPCODE_EVAL_SNAPPED
* OPCODE_EVAL_SAMPLE_INDEX
* OPCODE_EVAL_CENTROID

# Atomic instructions

* [OPCODE_ATOMIC_AND](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446819(v=vs.85).aspx)
* [OPCODE_ATOMIC_OR](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446829(v=vs.85).aspx)
* [OPCODE_ATOMIC_XOR](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446835(v=vs.85).aspx)
* [OPCODE_ATOMIC_CMP_STORE](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446821(v=vs.85).aspx)
* [OPCODE_ATOMIC_IMAX](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446825(v=vs.85).aspx)
* [OPCODE_ATOMIC_IMIN](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446827(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_AND](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447118(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_OR](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447131(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_XOR](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447137(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_EXCH](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447123(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_CMP_EXCH](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447120(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_IADD](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447125(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_IMAX](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447127(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_IMIN](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447129(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_UMAX](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447133(v=vs.85).aspx)
* [OPCODE_IMM_ATOMIC_UMIN](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447135(v=vs.85).aspx)

# Geometry instructions

* [OPCODE_CUT](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446866(v=vs.85).aspx)
* [OPCODE_EMIT](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447053(v=vs.85).aspx)
* [OPCODE_EMITTHENCUT](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447039(v=vs.85).aspx)
* [OPCODE_EMIT_STREAM](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447051(v=vs.85).aspx)
* [OPCODE_CUT_STREAM](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446863(v=vs.85).aspx)
* [OPCODE_EMITTHENCUT_STREAM](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447037(v=vs.85).aspx)
* [OPCODE_HS_DECLS](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447094(v=vs.85).aspx)
* [OPCODE_HS_CONTROL_POINT_PHASE](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447092(v=vs.85).aspx)
* [OPCODE_HS_FORK_PHASE](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447096(v=vs.85).aspx)
* [OPCODE_HS_JOIN_PHASE](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447098(v=vs.85).aspx)