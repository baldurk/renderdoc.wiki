Some of these may be easy to implement, I just haven't had a good example to base the implementation on & test against.

# Operands

* Groupshared memory
* Texture UAVs

# Functions & Flow control instructions

* [OPCODE_INTERFACE_CALL](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447069(v=vs.85).aspx)
* [OPCODE_CALL](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446849(v=vs.85).aspx)
* [OPCODE_CALLC](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446847(v=vs.85).aspx)
* [OPCODE_RET](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447216(v=vs.85).aspx) (this assumes that we don't have a 'callstack' of function calls to return from, and ends the shader currently)

# Texture instructions

* [OPCODE_EVAL_SNAPPED](http://msdn.microsoft.com/en-us/library/windows/desktop/ff471394(v=vs.85).aspx)
* [OPCODE_EVAL_SAMPLE_INDEX](http://msdn.microsoft.com/en-us/library/windows/desktop/ff471395(v=vs.85).aspx)
* [OPCODE_EVAL_CENTROID](http://msdn.microsoft.com/en-us/library/windows/desktop/ff471394(v=vs.85).aspx)

# UAV instructions

* [OPCODE_STORE_UAV_TYPED](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447238(v=vs.85).aspx)
* [OPCODE_STORE_UAV_RAW](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447236(v=vs.85).aspx)
* [OPCODE_STORE_UAV_STRUCTURED](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447237(v=vs.85).aspx)

# Atomic/thread instructions

These can all modify groupshared memory as well, as they can be easily implemented once that is implemented.
However it's also tricky as these opcodes are only relevant when multiple threads can be running in parallel which we don't simulate. They should still work, but they won't work as expected (especially when sync isn't implemented)

* [OPCODE_SYNC](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447241(v=vs.85).aspx) - how to implement this? no threads to sync to.
* [OPCODE_ATOMIC_AND](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446819(v=vs.85).aspx)
* [OPCODE_ATOMIC_OR](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446829(v=vs.85).aspx)
* [OPCODE_ATOMIC_XOR](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446835(v=vs.85).aspx)
* [OPCODE_ATOMIC_CMP_STORE](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446821(v=vs.85).aspx)
* [OPCODE_ATOMIC_IADD](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446823(v=vs.85).aspx)
* [OPCODE_ATOMIC_IMAX](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446825(v=vs.85).aspx)
* [OPCODE_ATOMIC_IMIN](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446827(v=vs.85).aspx)
* [OPCODE_ATOMIC_UMAX](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446831(v=vs.85).aspx)
* [OPCODE_ATOMIC_UMIN](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446833(v=vs.85).aspx)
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

# New D3D11.1+ instructions

These are not documented anywhere on the bytecode side, only hlsl side :weary:. Most of them are obvious though.

* [OPCODE_ABORT](http://msdn.microsoft.com/en-us/library/windows/desktop/ff728669(v=vs.85).aspx)
* OPCODE_DEBUGBREAK - ???
* OPCODE_DDIV - double divide
* OPCODE_DFMA - double fused multiply add
* OPCODE_DRCP - double reciprocal
* [OPCODE_MSAD](http://msdn.microsoft.com/en-us/library/windows/desktop/hh768927(v=vs.85).aspx)
* OPCODE_DTOI - double to int
* OPCODE_DTOU - double to uint
* OPCODE_ITOD - int to double
* OPCODE_UTOD - uint to double

Feedback functions (for tiled resources)
    
* OPCODE_GATHER4_FEEDBACK
* OPCODE_GATHER4_C_FEEDBACK
* OPCODE_GATHER4_PO_FEEDBACK
* OPCODE_GATHER4_PO_C_FEEDBACK
* OPCODE_LD_FEEDBACK
* OPCODE_LD_MS_FEEDBACK
* OPCODE_LD_UAV_TYPED_FEEDBACK
* OPCODE_LD_RAW_FEEDBACK
* OPCODE_LD_STRUCTURED_FEEDBACK
* OPCODE_SAMPLE_L_FEEDBACK
* OPCODE_SAMPLE_C_LZ_FEEDBACK
* OPCODE_SAMPLE_CLAMP_FEEDBACK
* OPCODE_SAMPLE_B_CLAMP_FEEDBACK
* OPCODE_SAMPLE_D_CLAMP_FEEDBACK
* OPCODE_SAMPLE_C_CLAMP_FEEDBACK
* [OPCODE_CHECK_ACCESS_FULLY_MAPPED](http://msdn.microsoft.com/en-us/library/windows/desktop/dn292083(v=vs.85).aspx)