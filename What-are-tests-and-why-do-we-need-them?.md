## What are tests?
Tests are piece of code - similar to implementation. But the purpose of tests is quite different:
- the test takes particular piece of implementation (lets say - a single classe, like `Calculator`),
- gives it near-real values (like, 2 and 7 in our example),
- executes some class' code (like `result = Calculator.multiply(2, 7)`),
- and checks (asserts, we say) if the output is as expected (`assert_that(result).is_equal_to(14)`).

That's all.

## Why do we need tests?
Code changes often. Refactors, implementing new features, even updates to 3rd party modules - all of them introduce modifications to already existing code. With tests, we can make quick checks if everything is working as before.

## Tests categories
Google is your friend. Good example of test categories: http://www.seguetech.com/the-four-levels-of-software-testing/

In our project, we are using mostly units (where environment is mostly mocked), integration (parts are mocked) and system tests (whole system is real).

## Mocked? What?
Mocks are, lets say - artificial objects that mimics real ones. Or do just what we told them to do. Quick example - we have integration test for FeatureExtractor class in our project (it is located in ... `/audiopyle/xtracter/xtracter/test/integration/test_feature_extractor.py`) and it looks like this (_yeah, you can scroll down to one-by-line analysis_):

`class FeatureExtractorIntegrationTest(unittest.TestCase):`
    `def setUp(self):`
        `self.mock_plugin_provider = Mock()`
        `test_segment_provider = LocalAudioSegmentProvider(XtracterUtils.get_test_resources_path())`
        `self.feature_extractor = FeatureExtractor(plugin_provider=self.mock_plugin_provider,`
                                                  `segment_provider=test_segment_provider)`

    `def test_should_analyze_with_first_plugin(self):`
        `test_file_audio_meta = AudioMeta(filename="102bpm_drum_loop_mono_44.1k.wav",`
                                         `channels_count=1,`
                                         `sample_rate=44100,`
                                         `frames_count=103936,`
                                         `bit_depth=16)`
        `self.mock_plugin_provider.get_all_plugins.return_value = [VampyPluginProvider().get_all_plugins()[0]]`
        `features = self.feature_extractor.extract(test_file_audio_meta)`
        `assert_that(features).is_not_empty()`

What happens there? Let's analyze the code. 
- In setUp method (which is called before each test method), we have: `self.mock_plugin_provider = Mock()` which tells that our `self.mock_plugin_provider` is not a real object (it's mock) and by default will not do  anything when called.
- Next line: `test_segment_provider = LocalAudioSegmentProvider(XtracterUtils.get_test_resources_path())` is a real object which will do actual job (read given audio file's data, in this case).
- Next line: `self.feature_extractor = FeatureExtractor(plugin_provider=self.mock_plugin_provider, segment_provider=test_segment_provider)` is a line where we actually create the instance of a class we want to test. And we provide all necessary dependencies to this class instance during creation (more on that later).
- Now, the actual test: `test_file_audio_meta = AudioMeta(...)` here we are creating some object which will be read in test (this file actually exists! The segment provider is real, it has to read existing object).
- The next line is more interesting: `self.mock_plugin_provider.get_all_plugins.return_value = [VampyPluginProvider().get_all_plugins()[0]]` - remember that mock-fancy-thing? Here we are actually using it's powers - we tell that artificial object: "Hey, when someone will call get_all_plugins() on you, please return this: ...". Basically what I wanted to achieve in this test was to limit number of plugins called on feature extraction to just one (first one, to be precise).
- Next line is actually calling the REAL FeatureExtractor isntance. I'm calling `self.feature_extractor.extract(test_file_audio_meta)` and store the results. How can I be sure that extractor actually uses that fancy-mock-thing and extracts features using only one plugin? I have passed it earlier as dependency - remember this line? `FeatureExtractor(plugin_provider=self.mock_plugin_provider, segment_provider=test_segment_provider)` - here I gave the mock to the extractor, so the extractor uses my mock internally. **This is called Dependency Injection pattern.**
- The last line: `assert_that(features).is_not_empty()` is just a check if extractor returned anything and the exception did not occur.

And why is this called an integration test? First thing - the segment provider is real, the feature extractor is real - so we test more than one code unit. Second thing - part of environment is real - we read actual file.

## Dependency injection (TO DO)
Nice and simple answer: http://stackoverflow.com/a/130862