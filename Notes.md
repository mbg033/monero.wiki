# Notes!


* 2016-02-20: 
> tests/core_tests target failed to build:
> 


`
16:53:43: Running steps for project bitmonero...
16:53:43: Starting: "/usr/bin/make" -j4
-- Could not find DEVELOPER_LOCAL_TOOLS in env (not required)
-- BOOST_IGNORE_SYSTEM_PATHS defaults to OFF
-- Could not find DEVELOPER_LIBUNBOUND_OLD in env (not required)
-- Building for a 64-bit system
-- Could not find DATABASE in env (not required unless you want to change database type from default: lmdb)
-- Could not find Berkeley DB >= 4.1 (missing:  BERKELEY_DB_INCLUDE_DIR BERKELEY_DB_LIBRARIES) 
-- BerkeleyDB not found and has been disabled.
-- Using LMDB as default DB type
-- Could not find miniupnp
-- Using miniupnpc from local source tree (/external/miniupnpc)
-- Looking for libunbound
-- Using 64-bit LMDB from source tree
-- Enabling AES support
-- Found Git: /usr/bin/git
-- Could NOT find GTest (missing:  GTEST_LIBRARY GTEST_MAIN_LIBRARY) 
Doxygen: graphviz not found - graphs disabled
-- Could NOT find Doxygen (missing:  DOXYGEN_EXECUTABLE) 
-- Configuring done
-- Generating done
-- Build files have been written to: /home/mbg033/dev/monero/build-bitmonero-Desktop_Qt_5_5_1_GCC_64bit-Debug
[  0%] Built target version
[  1%] [  8%] Built target lmdb
Built target upnpc-static
[ 10%] Built target otshell_utils
[ 11%] Built target blocks
[ 19%] Built target crypto
[ 19%] [ 53%] Built target mnemonics
Built target unbound
[ 54%] Built target cryptonote_protocol
[ 56%] Built target p2p
[ 57%] [ 60%] Built target gtest
Built target crypto-tests
[ 60%] Built target hash-tests
[ 62%] Built target common
[ 62%] Built target gtest_main
[ 63%] [ 63%] Built target blockchain_db
Built target daemonizer
[ 68%] Built target cryptonote_core
[ 68%] [ 69%] [ 69%] Built target simpleminer
Built target rpc
Built target connectivity_tool
[ 71%] Built target wallet
[ 71%] [ 71%] [ 72%] [ 74%] Built target blockchain_converter
Built target blockchain_dump
Built target blockchain_import
Built target blockchain_export
[ 75%] Built target hash-target-tests
[ 76%] [ 77%] Built target cn_deserialize
Built target functional_tests
[ 77%] Built target performance_tests
Scanning dependencies of target coretests
[ 78%] Built target core_proxy
[ 78%] [ 79%] Built target difficulty-tests
Building CXX object tests/core_tests/CMakeFiles/coretests.dir/chaingen_main.cpp.o
[ 80%] [ 81%] Built target net_load_tests_clt
Building CXX object tests/core_tests/CMakeFiles/coretests.dir/double_spend.cpp.o
[ 91%] Built target unit_tests
[ 91%] Building CXX object tests/core_tests/CMakeFiles/coretests.dir/ring_signature_1.cpp.o
[ 91%] Built target net_load_tests_srv
[ 91%] Building CXX object tests/core_tests/CMakeFiles/coretests.dir/tx_validation.cpp.o
In file included from /home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:31:0:
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_simple_chain_001]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:99:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_simple_chain_001>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_simple_chain_001>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_simple_chain_split_1]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:100:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_simple_chain_split_1>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_simple_chain_split_1>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = one_block]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:101:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<one_block>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<one_block>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_chain_switch_1]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:102:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_chain_switch_1>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_chain_switch_1>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_ring_signature_1]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:103:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_ring_signature_1>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_ring_signature_1>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_ring_signature_2]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:104:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_ring_signature_2>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_ring_signature_2>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_big_major_version]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:108:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_big_major_version>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_big_major_version>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_big_minor_version]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:109:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_big_minor_version>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_big_minor_version>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_ts_not_checked]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:110:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_ts_not_checked>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_ts_not_checked>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_ts_in_past]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:111:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_ts_in_past>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_ts_in_past>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_ts_in_future]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:112:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_ts_in_future>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_ts_in_future>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_invalid_prev_id]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:113:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_invalid_prev_id>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_invalid_prev_id>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_invalid_nonce]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:114:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_invalid_nonce>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_invalid_nonce>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_no_miner_tx]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:115:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_no_miner_tx>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_no_miner_tx>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_unlock_time_is_low]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:116:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_unlock_time_is_low>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_unlock_time_is_low>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_unlock_time_is_high]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:117:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_unlock_time_is_high>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_unlock_time_is_high>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_unlock_time_is_timestamp_in_past]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:118:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_unlock_time_is_timestamp_in_past>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_unlock_time_is_timestamp_in_past>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_unlock_time_is_timestamp_in_future]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:119:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_unlock_time_is_timestamp_in_future>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_unlock_time_is_timestamp_in_future>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_height_is_low]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:120:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_height_is_low>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_height_is_low>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_height_is_high]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:121:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_height_is_high>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_height_is_high>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_miner_tx_has_2_tx_gen_in]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:122:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_miner_tx_has_2_tx_gen_in>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_miner_tx_has_2_tx_gen_in>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_miner_tx_has_2_in]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:123:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_miner_tx_has_2_in>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_miner_tx_has_2_in>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_miner_tx_with_txin_to_key]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:124:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_miner_tx_with_txin_to_key>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_miner_tx_with_txin_to_key>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_miner_tx_out_is_small]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:125:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_miner_tx_out_is_small>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_miner_tx_out_is_small>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_miner_tx_out_is_big]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:126:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_miner_tx_out_is_big>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_miner_tx_out_is_big>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_miner_tx_has_no_out]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:127:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_miner_tx_has_no_out>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_miner_tx_has_no_out>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_miner_tx_has_out_to_alice]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:128:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_miner_tx_has_out_to_alice>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_miner_tx_has_out_to_alice>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_has_invalid_tx]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:129:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_has_invalid_tx>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_has_invalid_tx>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_is_too_big]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:130:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_is_too_big>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_is_too_big>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_invalid_binary_format]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:131:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_invalid_binary_format>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_invalid_binary_format>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_big_version]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:134:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_big_version>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_big_version>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_unlock_time]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:135:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_unlock_time>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_unlock_time>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_input_is_not_txin_to_key]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:136:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_input_is_not_txin_to_key>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_input_is_not_txin_to_key>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_no_inputs_no_outputs]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:137:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_no_inputs_no_outputs>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_no_inputs_no_outputs>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_no_inputs_has_outputs]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:138:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_no_inputs_has_outputs>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_no_inputs_has_outputs>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_has_inputs_no_outputs]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:139:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_has_inputs_no_outputs>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_has_inputs_no_outputs>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_invalid_input_amount]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:140:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_invalid_input_amount>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_invalid_input_amount>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_input_wo_key_offsets]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:141:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_input_wo_key_offsets>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_input_wo_key_offsets>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_sender_key_offest_not_exist]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:142:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_sender_key_offest_not_exist>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_sender_key_offest_not_exist>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_key_offest_points_to_foreign_key]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:143:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_key_offest_points_to_foreign_key>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_key_offest_points_to_foreign_key>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_mixed_key_offest_not_exist]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:144:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_mixed_key_offest_not_exist>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_mixed_key_offest_not_exist>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_key_image_not_derive_from_tx_key]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:145:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_key_image_not_derive_from_tx_key>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_key_image_not_derive_from_tx_key>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_key_image_is_invalid]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:146:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_key_image_is_invalid>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_key_image_is_invalid>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_check_input_unlock_time]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:147:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_check_input_unlock_time>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_check_input_unlock_time>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_txout_to_key_has_invalid_key]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:148:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_txout_to_key_has_invalid_key>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_txout_to_key_has_invalid_key>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_output_with_zero_amount]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:149:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_output_with_zero_amount>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_output_with_zero_amount>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_output_is_not_txout_to_key]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:150:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_output_is_not_txout_to_key>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_output_is_not_txout_to_key>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_tx_signatures_are_invalid]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:151:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_tx_signatures_are_invalid>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_tx_signatures_are_invalid>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_tx<false>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:154:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_tx<false> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_tx<false> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_tx<true>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:155:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_tx<true> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_tx<true> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_the_same_block<false>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:156:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_the_same_block<false> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_the_same_block<false> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_the_same_block<true>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:157:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_the_same_block<true> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_the_same_block<true> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_different_blocks<false>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:158:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_different_blocks<false> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_different_blocks<false> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_different_blocks<true>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:159:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_different_blocks<true> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_different_blocks<true> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_different_chains]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:160:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_different_chains>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_different_chains>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_alt_chain_in_the_same_block<false>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:161:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_alt_chain_in_the_same_block<false> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_alt_chain_in_the_same_block<false> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_alt_chain_in_the_same_block<true>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:162:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_alt_chain_in_the_same_block<true> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_alt_chain_in_the_same_block<true> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_alt_chain_in_different_blocks<false>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:163:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_alt_chain_in_different_blocks<false> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_alt_chain_in_different_blocks<false> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_double_spend_in_alt_chain_in_different_blocks<true>]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:164:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_double_spend_in_alt_chain_in_different_blocks<true> >::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_double_spend_in_alt_chain_in_different_blocks<true> >::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_uint_overflow_1]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:166:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_uint_overflow_1>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_uint_overflow_1>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_uint_overflow_2]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:167:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_uint_overflow_2>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_uint_overflow_2>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h: In instantiation of 'bool do_replay_events(std::vector<boost::variant<cryptonote::block, cryptonote::transaction, cryptonote::account_base, callback_entry, serialized_object<cryptonote::block>, serialized_object<cryptonote::transaction>, event_visitor_settings> >&) [with t_test_class = gen_block_reward]':
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen_main.cpp:169:5:   required from here
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:474:8: error: invalid initializer for array member 'const std::pair<unsigned char, long unsigned int> get_test_options<gen_block_reward>::hard_forks [1]'
 struct get_test_options {
        ^
/home/mbg033/dev/monero/bitmonero/tests/core_tests/chaingen.h:500:34: note: synthesized method 'constexpr get_test_options<gen_block_reward>::get_test_options()' first required here 
   get_test_options<t_test_class> gto;
                                  ^
make[2]: *** [tests/core_tests/CMakeFiles/coretests.dir/chaingen_main.cpp.o] Error 1
make[2]: *** Waiting for unfinished jobs....
[ 92%] Built target simplewallet
[ 95%] Built target daemon
make[1]: *** [tests/core_tests/CMakeFiles/coretests.dir/all] Error 2
make: *** [all] Error 2
16:53:56: The process "/usr/bin/make" exited with code 2.
Error while building/deploying project bitmonero (kit: Desktop Qt 5.5.1 GCC 64bit)
When executing step "Make"
16:53:56: Elapsed time: 00:13.
`
