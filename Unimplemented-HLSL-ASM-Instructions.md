The rest of these are probably hard to implement, or I'm missing dependencies (like GS/HS/DS debugging).

# Functions & Flow control instructions

* [OPCODE_INTERFACE_CALL](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447069(v=vs.85).aspx)
* [OPCODE_CALL](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446849(v=vs.85).aspx)
* [OPCODE_CALLC](http://msdn.microsoft.com/en-us/library/windows/desktop/hh446847(v=vs.85).aspx)
* [OPCODE_RET](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447216(v=vs.85).aspx) (this assumes that we don't have a 'callstack' of function calls to return from, and ends the shader currently)

# Attribute instructions

* [OPCODE_EVAL_SNAPPED](http://msdn.microsoft.com/en-us/library/windows/desktop/ff471394(v=vs.85).aspx)
* [OPCODE_EVAL_SAMPLE_INDEX](http://msdn.microsoft.com/en-us/library/windows/desktop/ff471395(v=vs.85).aspx)
* [OPCODE_EVAL_CENTROID](http://msdn.microsoft.com/en-us/library/windows/desktop/ff471394(v=vs.85).aspx)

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
* [OPCODE_MSAD](http://msdn.microsoft.com/en-us/library/windows/desktop/hh768927(v=vs.85).aspx)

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

# Other instructions

* [OPCODE_SYNC](http://msdn.microsoft.com/en-us/library/windows/desktop/hh447241(v=vs.85).aspx) - how to implement this? no threads to sync to.